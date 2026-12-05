# Longhorn

Block storage for workloads that need full POSIX filesystem semantics, which the
cluster's NFS (`nfs-client`) does not provide.

## Why it exists

NFS does not implement `renameat2(RENAME_NOREPLACE)`. OpenClaw 2026.9.x needs it
for a startup state migration, so it cannot run on NFS-backed state. Measured on
2026-09-28 from the same pod, same call:

| Volume | Rename to new target | Rename onto existing target |
|---|---|---|
| Longhorn (ext4) | OK | refused with `EEXIST` (correct) |
| NFS | `EINVAL` | `EINVAL` |

## Current scope: synergia-05 only

Only synergia-05 has the Talos prerequisites (`iscsi-tools`,
`util-linux-tools`) and a dedicated disk: the 62 GB eMMC, provisioned by a Talos
`UserVolumeConfig` and mounted at `/var/mnt/longhorn` (see the
`synergia-k8s-talos` repo). The RPi4 control-plane nodes get the extensions in
Phase 5 of the Cilium migration (`../../network/cilium/MIGRATION-FROM-FLANNEL.md`).

Until then, every Longhorn component is pinned to synergia-05, which means:

- **A pod can only mount a Longhorn volume if it runs on synergia-05.** Pin it
  with `nodeSelector: type: wk-amd`, or it will fail to attach.
- **One replica, no redundancy.** Backups are the only other copy.
- **Name the class explicitly:** `storageClassName: longhorn`. It is
  deliberately not the default StorageClass (there is none in this cluster).

## Managing it

**Settings live in Git**, in `defaultSettings` of `app/helm-release.yaml`.
Changing a setting from the UI or `kubectl` does stick (tested: not reverted
after two minutes), but it drifts silently from Git and can be overwritten the
next time the chart or its values change. Use the UI to look, Git to configure.

**UI:** https://longhorn.synergia.net.ar — behind Authelia with `two_factor`.
The UI and its API have no authentication of their own (both answer 200 with no
credentials) and can delete every volume, and every `synergia.net.ar`
subdomain reaches Traefik from the internet through Cloudflare. Unauthenticated
requests to `/`, `/v1/settings` and `/v1/volumes` all redirect to Authelia.

First login asks you to register a second factor (TOTP app or a
passkey/security key). Authelia first verifies your identity with a one-time
code, and the notifier here is the filesystem, so the code is written inside
the Authelia pod (valid 5 minutes):

```bash
kubectl exec -n security deploy/authelia -- cat /config/notification.txt
```

The registration is stored in Authelia's Postgres database, so it survives pod
restarts.

Without going through the internet:

```bash
kubectl -n longhorn-system port-forward svc/longhorn-frontend 8080:80   # http://localhost:8080
```

**Day to day with kubectl:**

```bash
kubectl get volumes.longhorn.io -n longhorn-system        # health and attachment
kubectl get nodes.longhorn.io -n longhorn-system          # nodes and disks
kubectl get backups.longhorn.io -n longhorn-system        # backups taken
kubectl get recurringjobs.longhorn.io -n longhorn-system  # schedules
```

The UI proxies the API unauthenticated. Since 2026-12-05 only Traefik can
reach it (`app/networkpolicy.yaml`); any other client of `longhorn-frontend`
is dropped and fires `CiliumPolicyDrops`. To use the API from a pod, add it
to that policy.

## Caveat: the webhook and synergia-05 downtime

Longhorn registers `validator.longhorn.io` with `failurePolicy: Fail`, and it
intercepts **every PVC `UPDATE` in the cluster**, not only Longhorn ones: no
namespace or object selector, core group `persistentvolumeclaims`.

While synergia-05 is down or rebooting, the webhook has no backend, so **any PVC
update anywhere is rejected** — including `nfs-client` PVCs, and including the
PV controller binding a newly created PVC. Pods whose PVCs are already bound
keep running. Everything recovers on its own once the node is back, since the
PV controller and Flux retry.

Patching the webhook does not work: longhorn-manager reconciles it back. The
exposure goes away once longhorn-manager runs on more than one node, since it is
a DaemonSet and the webhook service then has several backends.

## Reclaim policy is Retain

Deleting a PVC does not delete its data: the PV goes to `Released` and the
Longhorn volume stays. That is intentional, since there is only one replica. To
really delete one:

```bash
PV=$(kubectl get pvc <name> -n <ns> -o jsonpath='{.spec.volumeName}')
kubectl delete pvc <name> -n <ns>
kubectl delete pv "$PV"
kubectl delete volumes.longhorn.io -n longhorn-system "$PV"
```

## Backups

Target: `nfs://10.42.20.10:/srv/nfs4/k8s/longhorn-backups`. Backups are plain
files, so NFS works as a target even though it cannot host Longhorn's data.

Schedule: RecurringJob `backup-daily` (`config/recurring-job-backup.yaml`),
03:00 local / 06:00 UTC, keeps 7, group `default` — so any volume without its
own recurring-job group is covered. Longhorn turns it into a CronJob of the same
name in `longhorn-system`, which can be triggered on demand:

```bash
kubectl create job -n longhorn-system --from=cronjob/backup-daily backup-manual-$(date +%s)
```

### Restoring (verified 2026-09-28)

Tested end to end on OpenClaw's data volume: the restored copy had the same file
count and size as the live one, and its SQLite database passed
`PRAGMA integrity_check`.

1. Get the backup URL:
   ```bash
   kubectl get backups.longhorn.io -n longhorn-system \
     -o custom-columns='VOL:.status.volumeName,STATE:.status.state,URL:.status.url'
   ```
2. Create a StorageClass pointing at it, then a PVC on that class:
   ```yaml
   apiVersion: storage.k8s.io/v1
   kind: StorageClass
   metadata: {name: longhorn-restore}
   provisioner: driver.longhorn.io
   reclaimPolicy: Delete
   volumeBindingMode: Immediate
   parameters:
     numberOfReplicas: "1"
     fromBackup: "<url from step 1>"
     fsType: ext4
   ```
3. Wait for `volumes.longhorn.io/<pv>` to report `restoreRequired: false`, then
   mount it. The consuming pod must run on synergia-05.

## Draining synergia-05

`nodeDrainPolicy` is `allow-if-replica-is-stopped`. The default would block any
drain of a node holding a volume's last replica, which here is every drain of
synergia-05. The drain now proceeds once the consumer pod is gone and the
volume has detached.
