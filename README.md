# rsyslog klient pro Kubernetes

DaemonSet `rsyslog-client` běží na každém nodu clusteru (i na control-plane nodech),
čte logy kontejnerů z `/var/log/containers/*.log`, doplní k nim metadata z Kubernetes
(namespace, pod) a název clusteru a posílá je jako JSON přes TCP na centrální
rsyslog server `k8s-hq.agentes-it.com:514`.

Na serveru se logy ukládají do `/var/log/k8s/<cluster>/<namespace>/<aplikace>.log`.

## Soubory

| Soubor | Obsah |
|---|---|
| `client/rsyslog-config.yaml` | ConfigMap `rsyslog-client-config`: konfigurace rsyslogu (šablona), sysctl pro inotify, startovací skript |
| `client/rsyslog-rbac.yaml` | ServiceAccounty `rsyslog-agent` (čtení podů a namespaces) a `rsyslog-restarter` (restart DaemonSetu) s jejich rolemi |
| `client/rsyslog-daemonset.yaml` | DaemonSet `rsyslog-client` |
| `client/rsyslog-cronjob.yaml` | CronJob `rsyslog-clients-restart`: týdenní restart DaemonSetu, ve výchozím stavu pozastavený (`suspend: true`) |
| `client/rsyslog-daemonset-minimal.yaml` | Minimální varianta DaemonSetu pro testování, nepoužívá se |
| `server/rsyslog.d/90-k8s-receiver.conf` | Konfigurace přijímacího rsyslog serveru `k8s-hq` |
| `server/logrotate.d/k8s-receiver` | Rotace logů na serveru `k8s-hq` |

Objekty v `client/` patří do namespace `kube-system`.

## Clustery

Všechny příkazy `kubectl` v tomto návodu se spouštějí tam, kde `kubectl` už míří na
cílový cluster (bez dalších parametrů). Před spuštěním ověřte, že jste ve správném clusteru:

```bash
kubectl cluster-info
kubectl -n kube-system get configmap cluster-identity -o jsonpath='{.data.name}'
```

## Před prvním nasazením: název clusteru

Název clusteru, který se posílá s každým řádkem logu (proměnná `CLUSTER_NAME`),
se čte z ConfigMapy `kube-system/cluster-identity`. Manifesty jsou díky tomu
stejné pro všechny clustery.

Do každého clusteru jednou vytvořit malou ConfigMapu s jeho názvem. Klíč se musí
jmenovat `name`; hodnota je název clusteru a objeví se v cestě k logům na serveru
(`/var/log/k8s/<název-clusteru>/...`). Příklad pro cluster `acme_stage`:

```bash
kubectl -n kube-system create configmap cluster-identity --from-literal=name=acme_stage
```

Kontrola (vypíše `acme_stage`):

```bash
kubectl -n kube-system get configmap cluster-identity -o jsonpath='{.data.name}'
```

Bez této ConfigMapy pody rsyslogu nenastartují (`CreateContainerConfigError`).

## Nasazení

Z kořene repa:

```bash
kubectl apply -f client/rsyslog-config.yaml -n kube-system
kubectl apply -f client/rsyslog-rbac.yaml -n kube-system
kubectl apply -f client/rsyslog-daemonset.yaml -n kube-system
kubectl apply -f client/rsyslog-cronjob.yaml -n kube-system
```

Před nasazením je dobré se podívat, co se v clusteru změní:

```bash
kubectl diff -f client/rsyslog-config.yaml -f client/rsyslog-daemonset.yaml -n kube-system
```

Změna samotné ConfigMapy pody nerestartuje. Pokud se mění jen konfigurace, je potřeba
DaemonSet restartovat ručně:

```bash
kubectl -n kube-system rollout restart daemonset/rsyslog-client
```

## Kontrola po nasazení

```bash
kubectl -n kube-system rollout status daemonset/rsyslog-client
kubectl -n kube-system get pods -l app=rsyslog-client -o wide
kubectl -n kube-system top pods -l app=rsyslog-client
```

Modul `impstats` vypisuje každých 5 minut do logu podu statistiky front a paměti (JSON):

```bash
kubectl -n kube-system logs daemonset/rsyslog-client --tail=50
```

## Provozní poznámky

- **Paměť:** kontejner má request 128Mi a limit 512Mi. Fronty jsou omezené
  (ruleset 10 000 zpráv, odesílání 5 000 zpráv) a cache `mmkubernetes` se pravidelně
  promazává. Dřív rsyslog bez limitů rostl až na jednotky GiB na node.
- **Stav čtení souborů:** imfile si ukládá pozice v souborech do `/var/spool/rsyslog`,
  který je na nodu v `/var/lib/rsyslog-k8s-client`. Po restartu podu tak logy neposílá
  znovu od začátku. Úplně první nasazení s tímto adresářem pošle jednou všechny
  aktuální logy na nodech znovu.
- **Image:** `rsyslog/rsyslog` s pevným tagem (ne `latest`), aby všechny nody běžely na
  stejné verzi. Startovací skript při každém startu instaluje balíčky přes `apt`,
  takže pod při startu potřebuje přístup k internetu.
- **Týdenní restart:** CronJob `rsyslog-clients-restart` je pozastavený. Zapnout:

  ```bash
  kubectl -n kube-system patch cronjob rsyslog-clients-restart -p '{"spec":{"suspend":false}}'
  ```

## Odinstalace

```bash
kubectl delete -f client/rsyslog-cronjob.yaml -n kube-system
kubectl delete -f client/rsyslog-daemonset.yaml -n kube-system
kubectl delete -f client/rsyslog-rbac.yaml -n kube-system
kubectl delete -f client/rsyslog-config.yaml -n kube-system
```

ConfigMapa `cluster-identity` se tím nemaže; může ji používat i něco jiného.
Adresář `/var/lib/rsyslog-k8s-client` na nodech zůstane.
