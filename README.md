# Ticket Platform

A small ticket-booking application with a complete local Kubernetes delivery story. Browse events, reserve tickets, and watch a simulated payment move your order from **pending** to **confirmed** or **failed**.

The application is deliberately small. The project demonstrates scheduling, bounded autoscaling, network isolation, durable jobs, resource monitoring, GitOps reconciliation, and metric-driven canary releases.

## Architecture

```mermaid
flowchart LR
  Browser --> MetalLB --> Traefik
  Traefik --> Web[React / Nginx]
  Traefik --> Catalog[Go catalog API]
  Traefik --> Booking[Go booking API: stable + canary]
  Catalog --> PostgreSQL
  Booking --> PostgreSQL
  Worker[Go payment workers] --> PostgreSQL
  Prometheus --> Catalog
  Prometheus --> Booking
  Prometheus --> Worker
  Prometheus --> Containers[Container / node metrics]
  Grafana --> Prometheus
  Rollouts[Argo Rollouts] --> Traefik
  Rollouts --> Prometheus
```

The catalog API, booking API, and payment workers share a Go module and a PostgreSQL database. The backend container runs a different command for each service. React, served by Nginx, is the fourth application workload and calls the APIs rather than accessing PostgreSQL directly. Reservations and payment jobs commit in one transaction; leased workers process jobs without a separate message broker. PostgreSQL roles separate catalog reads, booking writes, and worker updates.

## Get started

Requirements: Linux with Docker Engine access, approximately 8 GB available RAM, Go 1.26+, Node 24+, Python 3 with `venv` and `pip`, GNU Make, `curl`, `jq`, and `rg`. `make tools` installs missing kind, kubectl, and Helm binaries under `.local/bin` and reuses binaries already available on `PATH`; it never changes system packages. Cluster images, Helm charts, and downloaded tool versions are pinned in [versions.env](versions.env).

```bash
git clone --branch main https://github.com/wmcbay13/ticket-platform.git
cd ticket-platform
python3 -m venv .local/venv
source .local/venv/bin/activate
python -m pip install PyYAML==6.0.3
npm ci --prefix web
make tools
make test
make integration
make bootstrap
make status
make smoke
```

Reactivate the virtual environment with `source .local/venv/bin/activate` when running commands from a new terminal.

Bootstrap creates `ticket-platform` with one control-plane and two workers. It installs Cilium and Argo CD from the same pinned values that Argo CD subsequently manages, creates local credentials, and applies the root Argo application. Argo CD installs the remaining components. Bootstrap then configures a MetalLB address pool from the actual Docker subnet. The pool, credentials, kubeconfig, caches, and PostgreSQL data live under ignored `.local/`.

The cluster follows GitHub, not your local checkout. Argo CD deploys the app from the `gitops-demo` branch of `https://github.com/wmcbay13/ticket-platform.git`. The same branch supplies the chart versions and values for the platform components; the charts themselves come from their public Helm repositories. Apart from the bootstrap steps below, manifest changes must be on that branch to reach the cluster, and application code must be in a published image that the branch references.

Bootstrap takes these from local files: the kind configuration, the kind node image version and first-install chart versions in `versions.env`, the first install of Cilium and Argo CD, the app namespaces, the generated credentials, the root Argo application, and the MetalLB pool. Argo CD then manages Cilium, Argo CD itself, and the app namespaces from the branch.

Every cluster bootstrapped with these manifests follows the same branch, so a push to it affects all of them. The repository URL is hardcoded in the manifests: a cluster bootstrapped from a fork still deploys from the original repository.

Open the application URL printed by `make status`. The MetalLB IP is reachable from the Linux host. No public DNS or internet-facing listener is configured.

```bash
make grafana-ui       # http://localhost:3000 — admin; password is the "grafana" value in .local/credentials.json
make argocd-ui        # http://localhost:8085 — admin
make argocd-password  # print Argo CD's initial password explicitly
```

Dashboards include **Ticket Platform — Operations** and the Kubernetes container/resource dashboards bundled with kube-prometheus-stack. Metrics Server supplies HPA metrics; Prometheus supplies dashboards and canary analysis.

## GitOps delivery

```mermaid
flowchart LR
  Main[Push to main] --> Checks[Tests + build + scan]
  Checks --> GHCR[GHCR: scanned images]
  GHCR --> Snapshot[gitops-demo: immutable digests]
  Snapshot --> ArgoCD[Argo CD: pull + reconcile]
  ArgoCD --> Cluster[kind workloads]
  Cluster --> Canary[Booking API canary: 10% → 50% → 100%]
  Canary --> Analysis[Prometheus quality checks]
```

- Changes to `main` run application tests, manifest/chart checks, and image scans before release.
- A successful push to `main` publishes the exact scanned images and updates `gitops-demo` with digests and `release.json` source provenance. Superseded builds do not promote.
- GitHub Actions holds no kubeconfig and cannot reach the local cluster. Argo CD polls Git and performs the deployment.
- The booking API uses Argo Rollouts and Traefik weighted services. At 10% and 50%, three measurements require at least 100 canary requests in the preceding two minutes, 5xx fraction at most 1%, and p95 latency at most 500 ms. Missing samples produce an inconclusive analysis and pause promotion. Run `make canary-traffic` during a release.
- Failed analysis returns traffic to stable pods. It leaves the failed desired version visible in Git and Argo; repair desired state by reverting the deployment commit. Controller-owned weights, selectors, and HPA replica counts are excluded from reconciliation.

## Demonstrations

See the step-by-step [demo runbook](docs/runbook.md).

`make canary-good`, `make canary-fail`, and `make canary-restore` commit and push to `gitops-demo` on your clone's `origin`, so they need push access there. Without it, the push is rejected and the cluster does not change, so skip these three commands. A push to the original repository affects [every cluster that follows the branch](#get-started). In a fork's clone, they target the fork's `gitops-demo`, which the cluster does not watch, and fail if the fork has no such branch. The other commands in the table do not need push access.

| Command | Demonstration |
| --- | --- |
| `make smoke` | Success, decline, retry, and duplicate-safe reservations |
| `make analysis-test` | PromQL checks for healthy, failing, and insufficient traffic |
| `make load` | Catalog-read traffic ramp from 20 to 500 requests/sec; HPA scaling and resource graphs |
| `make failure-pod` | Kubernetes replaces a catalog pod |
| `make failure-database-pod` | Restart PostgreSQL and verify order/inventory persistence |
| `make failure-worker-node` | Stop the stateless worker node, verify recovery, then restore it |
| `make policy-test` | Authorized database traffic succeeds; unauthorized API/database traffic fails |
| `make drift-demo` | Argo CD repairs a live CPU-request change |
| `make canary-good` | Publish a healthy booking template revision (pushes to `gitops-demo`) |
| `make canary-fail` | Publish an intentionally failing booking canary (pushes to `gitops-demo`) |
| `make canary-traffic` | Generate booking traffic for analysis (ten minutes by default) |
| `make canary-restore` | Restore the canonical booking template after demos (pushes to `gitops-demo`) |

Load summaries are saved under `.local/results/`. The load scenario checks fewer than 1% failed requests and p95 below 500 ms; these are demo acceptance targets, not hardware-independent capacity claims. See [validation evidence](docs/validation.md) for measured results.

Run recovery demonstrations sequentially after any canary finishes. The database-pod test causes a brief outage; the node test stops `ticket-platform-worker2` and restores it automatically. Placement constraints apply to newly scheduled pods, so replacements can remain on the surviving worker after the other node returns.

![Measured traffic, HPA replicas, and CPU during the local spike test](docs/evidence/spike.png)

## Application contract and limitations

See [API documentation](docs/api.md), [failure model](docs/failure-model.md), and [troubleshooting](docs/troubleshooting.md).

This version uses guest bookings, opaque order URLs, event quantities rather than seat assignments, and simulated payments. It has no accounts or real payment integration. kind nodes share one host and kernel. Autoscaling adds pods within fixed local capacity; it does not provision machines. PostgreSQL is single-instance and its volume is tied to the first worker. The node-failure demo targets the other worker. Cluster/controller failure and database failover are outside the demonstrated recovery scope.

`make teardown` removes the named cluster and retains `.local/data` and credentials. Preserve both together to reuse the database. Deleting the data directory is an explicit reset and is not part of teardown.
