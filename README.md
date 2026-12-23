# synergia-k8s

GitOps repository for a home-lab Kubernetes cluster running Talos Linux.
[Flux](https://fluxcd.io/) reconciles everything under `bootstrap/kubernetes/apps/`
into the cluster; changes reach it only through Git.

## Stack

| Area        | Components                                            |
|-------------|-------------------------------------------------------|
| Network     | Cilium, MetalLB, Traefik, CoreDNS                     |
| Security    | cert-manager, Authelia (forward auth and OIDC)        |
| Storage     | Longhorn, NFS subdir provisioner                      |
| Monitoring  | Prometheus, Alertmanager, Loki, Alloy, Grafana        |
| Databases   | Zalando Postgres Operator                             |
| Maintenance | Renovate, descheduler, Reloader, kubelet-csr-approver |

## Layout

```
bootstrap/kubernetes/apps/
├── flux-system/   # Flux components and the Kustomizations, with their dependsOn order
├── namespaces/    # Every namespace, declared only here
├── secrets/       # SOPS-encrypted Secrets
├── system/        # Cluster-wide controllers, and API access for the UPS shutdown script
├── network/       # CNI, load balancer, ingress and DNS
├── storage/       # StorageClasses and their provisioners
├── security/      # Authentication
├── monitoring/    # Metrics, logs, dashboards and alerting
├── tools/ agents/ media/ finance/   # Applications
└── declarations/  # Entry point of the `apps` Kustomization (today, `media/`)
```

Most apps keep their manifests in `app/`, with their own `kustomization.yaml`.
A few directories have their own Flux Kustomization so they apply in the right
order: `metallb/install` before the MetalLB address pools, `traefik/middlewares`
before the apps that use them, and `longhorn/config` after Longhorn's CRDs.

## Secrets

Secrets are encrypted with [SOPS](https://github.com/getsops/sops) and
[age](https://age-encryption.org/) before they are committed. `.sops.yaml` holds
only the age public key and encrypts the `data` and `stringData` fields. The
private key never enters this repository; Flux decrypts in the cluster.

## How changes land

1. Open a pull request against `main`; nothing is committed to `main` directly.
2. After the merge, Flux pulls `main` and applies each Kustomization in dependency order.
3. [Renovate](https://docs.renovatebot.com/) runs in the cluster and opens pull
   requests for chart and image updates (`renovate.json`). Some low-risk updates
   auto-merge; the rest are reviewed.

## CI

- `logical-backup-image.yaml` builds the multi-arch Postgres logical-backup image
  from `tools/postgresql/utils/backup/` and publishes it to GHCR, tagged with `VERSION`.
- `renovate-telegram-notify.yaml` posts to Telegram when Renovate opens a PR.

## License

[LICENSE](LICENSE)
