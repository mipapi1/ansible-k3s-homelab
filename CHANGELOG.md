# Changelog

## v1.4.10

- monitoring: Longhorn trims the metrics and logs volumes weekly (job `trim-weekly`)
- monitoring: an expired Proxmox session no longer counts as a failed login

## v1.4.9

- monitoring: the logs NetworkPolicy blocked syslog from allowed senders; VictoriaLogs gets
  1536Mi, 768Mi was too little for the first start. The syslog Service has no NodePort, which
  would have skipped the sender check
- monitoring: the log alerts are checked every minute instead of every 5

## v1.4.8

- monitoring: central logs (`monitoring_logs: true`): VictoriaLogs, a collector on every
  node, optional syslog from other devices, and alerts on failed sign-ins. Off by default

## v1.4.7

- forgejo: PostgreSQL 18.7 (minor update; the database restarts once)

## v1.4.6

- security: Forgejo 15.0.15 and Grafana 13.4.1, set as image tags because the charts
  don't ship them yet

## v1.4.5

- headlamp: image 0.47.0, in step with chart 0.47.0 (it was still pinned to 0.45.0)
- `examples/inventory.yml`: k3s v1.37.4

## v1.4.4

- charts: longhorn 1.13.1, argo-cd 10.20.14 (Argo CD v3.6.7), forgejo 17.3.5,
  cloudnative-pg 0.30.0 (operator 1.31.0), headlamp 0.47.0,
  victoria-metrics-k8s-stack 0.102.0 (VictoriaMetrics v1.159.0, Grafana 13.4.0)
- external-secrets 3.0.0 (major): the chart splits its aggregated edit role and adds
  an `external-secrets-platform-admin` ClusterRole. The controller's service account,
  used by the Vault ClusterSecretStore, is unchanged; stored API versions stay `v1`
- images: authelia's redis 8.12.2, prometheus-pve-exporter 3.12.0

## v1.4.3

- monitoring: the chart's pre-upgrade job applies the VictoriaMetrics CRDs before each
  upgrade (`victoria-metrics-operator.crds.upgrade.enabled`); without it the 0.100.0
  operator crash-looped on the missing `VMEstimator` CRD
- CI and `examples/requirements.yml`: k3s-ansible 1.3.0
- `galaxy.yml` version matches the release tag again (it said 1.4.0 for v1.4.1 and v1.4.2)

## v1.4.2

- charts: argo-cd 10.20.4, external-secrets 2.15.0, victoria-metrics-k8s-stack 0.100.0
  (removes the default dashboards that overlap or have no data), cloudnative-pg 0.29.2,
  headlamp 0.46.0, csi-driver-nfs 4.13.6

## v1.4.1

- forgejo: chart 17.3.3 (Forgejo 15.0.12)

## v1.4.0

- monitoring: far fewer alert messages. One message per alert name instead of per alert
  name and namespace, sent after a 2m wait so an outage's alerts arrive together; group
  changes at most every 6h (so a shorter problem gives 2 messages, firing and resolved);
  an alert still firing is repeated after ~5 days instead of 12h
  (`monitoring_alert_group_by`, `_group_wait`, `_group_interval`, `_repeat_interval`)
- monitoring: while a node alert fires (`monitoring_node_alerts`), the per-app alerts it
  causes (`monitoring_node_symptom_alerts`) are not sent; `AlertingRulesError` silences
  `RecordingRulesError` (both fire when vmalert can't reach VictoriaMetrics)

## v1.3.0

- longhorn: weekly filesystem trim of every volume (RecurringJob `trim-weekly`,
  `longhorn_trim_cron`, Sunday 02:00) and `removeSnapshotsDuringFilesystemTrim`
  (`longhorn_remove_snapshots_during_trim`), so space from deleted files is given back even
  though the nightly backup keeps a snapshot

## v1.2.2

- monitoring: ntfy pushes carry at most 5 alerts (`max_alerts`); bigger groups went over
  ntfy's message size limit and were rejected (email still gets every alert)

## v1.2.1

- monitoring: VMSingle memory limit 1Gi -> 2Gi (was OOMKilled at ~244k series)

## v1.2.0

- authelia: `authelia_oidc_apps` adds OpenID Connect clients for more apps ("Log in with
  Authelia"); each may be used by group `admins` and group `app-<name>`, with 2FA. Client
  secrets come from `files/oidc-secrets.sh --app <name>`; the role waits until they reach the
  cluster before restarting Authelia.
- authelia: every key in `secret/k8s/authelia/oidc` is synced (as `oidc-<key>`), so new client
  hashes need no ExternalSecret change

## v1.1.0

- longhorn: spread replicas over the nodes (`longhorn_replica_auto_balance: best-effort`)
  and delete replica data no volume uses any more (`longhorn_orphan_auto_deletion:
  replica-data`)
- Example inventory: kubelet removes unused images from 70% disk use, before Longhorn's
  25% minimum free space is reached

## v1.0.0

First public release, extracted from a running three-node k3s homelab.

- Roles: nfs, igpu, nfs_csi, longhorn, argocd, external_secrets, cloudnative_pg, forgejo,
  authelia, k3s_oidc, monitoring, headlamp, registry_mirror
- Example playbook and inventory (k3s via k3s-io/k3s-ansible)
- Render test for every template
