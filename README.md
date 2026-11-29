# agele-infra

Production infrastructure for [Agele](https://github.com/jog01/agele) ([backend](https://github.com/jog01/agele), [frontend](https://github.com/jog01/agele-web)): Kubernetes with Helm, Cloudflare in front, Tailscale for admin access, Terraform for everything outside the cluster, Argo CD for everything inside it.

**Status:** nothing is deployed yet. [docs/go-live.md](docs/go-live.md) takes an empty AWS account to production, staging first.

```mermaid
flowchart LR
  user([Users]) --> cf[Cloudflare<br/>DNS, WAF, rate limits]
  cf -->|Tunnel, outbound only| k8s
  admin([Admins]) -->|Tailscale| k8s
  subgraph k8s[EKS cluster, private subnets, 3 zones]
    web[agele-web] & api[agele-api] & ws[agele-ws] --> data[(Postgres + Redis)]
    worker[agele-worker] & feed[agele-feed] --> data
  end
  data -->|WAL + base backups| s3[(S3, KMS)]
```

| | |
|---|---|
| Cluster | EKS 1.34, managed Bottlerocket nodes across 3 zones ([GKE notes](docs/gke.md)) |
| Public traffic | Cloudflare Tunnel only; no public load balancer or node ports |
| Admin access | Tailscale: kubectl, Argo CD, Grafana, psql |
| Postgres | CloudNativePG, 3 instances, sync replication, TLS 1.3 only, PITR backups to S3 |
| Redis | StatefulSet with AOF, auth and `noeviction` for BullMQ |
| Secrets | Bitwarden Secrets Manager synced by External Secrets |
| Delivery | Argo CD app-of-apps, images from GHCR |
| IaC | Terraform: AWS, Cloudflare, Tailscale |

| Environment | Web | API and WebSocket | Cluster |
|---|---|---|---|
| staging | `staging.agele.xyz` | `staging-api.agele.xyz`, `/ws` | `agele-staging`, 1 replica min, 2 Postgres instances |
| production | `agele.xyz` | `api.agele.xyz`, `/ws` | `agele-production`, 2 replicas min, 3 Postgres instances |

## Delivery

```mermaid
flowchart LR
  app[Merge to main in<br/>agele / agele-web] --> ghcr[(GHCR image<br/>sha-&lt;commit&gt;)]
  ghcr --> bump[PR bumping the tag in<br/>environments/&lt;env&gt;/agele.yaml]
  bump -->|merge| argo[Argo CD sync]
  argo --> data[agele-data] --> secrets[ExternalSecrets] --> mig[migrate Job] --> apps[Deployments]
```

Git is the only way to change a cluster: Argo CD syncs with self-heal and prune, images are pinned by commit SHA, and a failed migration stops the rollout. [Operations](docs/operations.md) covers deploys and rollbacks.

## Layout

| Path | What |
|---|---|
| [`charts/agele`](charts/agele) | api, ws, worker, feed, web, migration Job, cloudflared, NetworkPolicies, HPAs, PDBs |
| [`charts/agele-data`](charts/agele-data) | CloudNativePG cluster, backups, Redis, data NetworkPolicies |
| [`charts/platform-config`](charts/platform-config) | Encrypted StorageClass, Bitwarden store, Tailscale operator secret, tailnet ingresses |
| [`charts/argocd-apps`](charts/argocd-apps) | One Argo CD Application per component, in sync-wave order |
| [`platform/`](platform) | Values for the upstream operators (cert-manager, External Secrets, CloudNativePG, Tailscale, monitoring, Argo CD) |
| [`environments/`](environments) | `staging` and `production` values for every chart |
| [`bootstrap/`](bootstrap) | Root Argo CD Application per environment |
| [`terraform/`](terraform) | `global` (Cloudflare zone, Tailscale ACL) and `envs/<env>` (VPC, EKS, KMS, S3, tunnel) |

## Docs

| Doc | Covers |
|---|---|
| [Architecture](docs/architecture.md) | Components, public and admin paths, data, secrets, delivery, failure modes |
| [Go-live](docs/go-live.md) | Every step from an empty AWS account to production, and open decisions |
| [Operations](docs/operations.md) | Deploys, rollbacks, point-in-time restores, secret rotation, scaling, upgrades |
| [Security](docs/security.md) | How the database compares to RDS and what each boundary enforces |
| [GKE](docs/gke.md) | What changes on Google Cloud |

## Checks

CI runs on every PR ([validate.yml](.github/workflows/validate.yml)): `helm lint`, `helm template` for both environments, `kubeconform` against Kubernetes 1.34 and CRD schemas, `terraform fmt` and `terraform validate`. Locally, with Helm 3.17+, kubeconform and Terraform 1.10+ installed (CI pins Helm 3.22.1, kubeconform 0.8.0, Terraform 1.17.2):

```bash
make check      # lint + kubeconform + terraform
make render     # rendered manifests per environment in .render/
```
