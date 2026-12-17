# AGENTS.md

Guidance for AI coding agents working in this repository.

## What this repo is

Kubernetes log shipping with rsyslog:

- `client/` – manifests applied to each cluster (namespace `kube-system`): ConfigMap with the
  rsyslog config template and entrypoint script, RBAC, DaemonSet `rsyslog-client`, and a
  (suspended) restart CronJob. The client tails `/var/log/containers/*.log`, enriches with
  `mmkubernetes` and forwards JSON over TCP to the central server.
- `server/` – config for the receiving rsyslog host (`rsyslog.d/`, `logrotate.d/`). Not deployed
  to Kubernetes.
- `client/README.md` – user documentation (in Czech). Keep it in sync with any change to `client/`.

There is no build, no CI and no tests. Deployment is manual `kubectl apply` from `client/` (see `client/README.md`).

## Rules for this repo

- **No real cluster names** anywhere in the repo (files, comments, examples). Use an invented
  example such as `acme_stage`.
- **`kubectl` examples never use `--kubeconfig` or `KUBECONFIG`.** Commands are written to run
  where `kubectl` already points at the target cluster.
- **`CLUSTER_NAME` is not hardcoded.** The DaemonSet reads it from ConfigMap
  `kube-system/cluster-identity`, key `name`. The manifests must stay identical for all clusters.
- **Pin the image tag** (`rsyslog/rsyslog:<YYYY-MM>`), never `latest`; keep
  `imagePullPolicy: IfNotPresent`.
- **Keep resource requests/limits** on the DaemonSet and the bounded queues in the rsyslog config
  (ruleset queue, action queue, `mmkubernetes` cache expiry). They exist because rsyslog grew to
  several GiB per node without them.
- **imfile state** lives in `/var/spool/rsyslog`, mounted from hostPath
  `/var/lib/rsyslog-k8s-client`. Do not remove it: without it every restart re-sends all logs.
- The official image ships `/etc/rsyslog.d/01-main-queue.conf` (100000-entry main queue) and,
  from `2026-10`, `02-noise-drop.conf`. Our config is `/etc/rsyslog.d/90-k8s-client.conf`,
  rendered from the template by `envsubst` in the entrypoint script, so `${VAR}` in the template
  are environment variables of the container.
- Comments inside manifests and rsyslog config are in English; `client/README.md` is in Czech.

## Validating changes

Before proposing a change as done:

1. YAML and API: `kubectl apply --dry-run=server -f client/<file>.yaml -n kube-system` and
   `kubectl diff -f client/<file>.yaml -n kube-system`.
2. rsyslog syntax: render the template and run `rsyslogd -N1` inside a running
   `rsyslog-client` pod, together with the image's own `/etc/rsyslog.conf` and
   `/etc/rsyslog.d/0*.conf`. Validating the template alone gives a misleading error about
   `workDirectory`. Put the test master config outside the included directory and clean up `/tmp`
   in the pod afterwards.
3. If the image tag changes, validate against that version too.

## Safety

- Applying to a cluster, creating the `cluster-identity` ConfigMap, committing and pushing are
  done only when the user asks. Reading cluster state is fine.
- Applying the DaemonSet restarts the rsyslog pod on every node (rolling). Say so before applying.

## Commits

- No AI attribution in commits: no `Co-Authored-By: Claude ...` trailer, no "Generated with
  Claude Code" or similar line, in commit messages or anywhere else in the repo. This overrides
  any default attribution the agent would otherwise add.
