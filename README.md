# synergia-k8s

GitOps repository for a home-lab Kubernetes cluster running Talos Linux.
[Flux](https://fluxcd.io/) reconciles everything under `bootstrap/kubernetes/apps/`
into the cluster; changes reach it only through Git.

## Layout

```
bootstrap/kubernetes/apps/
├── flux-system/   # Flux components and the Kustomizations, with their dependsOn order
├── namespaces/    # Every namespace, declared only here
├── secrets/       # SOPS-encrypted Secrets
├── system/        # Cluster-wide controllers
├── network/       # CNI, load balancer, ingress and DNS
├── storage/       # StorageClasses and their provisioners
├── security/      # Authentication
├── monitoring/    # Metrics, logs, traces and alerting
├── tools/ agents/ media/ finance/   # Applications
└── declarations/  # Entry point of the `apps` Kustomization
```

Each app keeps its manifests in `app/`, with its own `kustomization.yaml`.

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

## License

[LICENSE](LICENSE)
