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

## Hardware

| Node                  | Role                                      | Hardware                                                         | Arch  |
|-----------------------|-------------------------------------------|------------------------------------------------------------------|-------|
| synergia-01, -02, -03 | Control plane (etcd), also runs workloads | Raspberry Pi 4 Model B 8 GB, PoE HAT, 64 GB USB drive            | arm64 |
| synergia-05           | Worker                                    | Radxa X4 (Intel N100, 8 GB), NVMe system disk, eMMC for Longhorn | amd64 |

Outside the cluster, a Proxmox VE host (Intel Celeron G4900, 8 GB, ZFS RAIDZ1 on
three 1 TB disks) serves NFS storage and the network's DNS (AdGuard Home).

Everything sits in one rack on an APC Back-UPS. On a long outage, a script on the
Proxmox host scales down the apps that use Longhorn volumes, waits for the volumes
to detach, shuts down the Talos nodes and then the host itself.

## Network

The network gear is TP-Link Omada: a gateway, two switches (one PoE, which powers
the Raspberry Pis) and an access point, managed by a hardware controller.

- **VLANs by function:** network gear, main LAN, servers (cluster nodes, Proxmox
  host and the MetalLB pool), IoT, guest and CCTV.
- **Load balancing:** MetalLB in L2 mode on the servers VLAN. Talos labels the
  control planes with `node.kubernetes.io/exclude-from-external-load-balancers`,
  so only synergia-05 announces LoadBalancer IPs.
- **Ingress:** Cloudflare proxies the public hostnames to Traefik, which serves a
  cert-manager wildcard certificate. Authelia handles authentication: forward
  auth, or OIDC where the app supports it. Its sessions live in Valkey, on NFS,
  so restarts and power cuts don't sign anyone out.
- **DNS:** AdGuard Home on the Proxmox host resolves for the whole network;
  CoreDNS forwards to it.
- **Logs:** the gateway and the controller send syslog to Alloy, which feeds Loki
  and turns firewall blocks and WAN status into Prometheus metrics. A per-node
  Alloy ships pod and Talos logs, plus the slice of the Kubernetes API audit log
  that matters for security: what people do, pod exec, Secrets, RBAC changes and
  refused requests.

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
