# bagel-argo-configs

What runs in each Kubernetes cluster of the Bagel Angle project, in the form ArgoCD reads. Each cluster runs its own ArgoCD, and a change reaches a cluster only through a commit here.

## Layout

| Folder | What it holds |
|---|---|
| [`argo/`](argo/) | Each cluster's root Application. It points the cluster's ArgoCD at the cluster's folder in `argocd-apps/`. |
| [`argocd-apps/dev/`](argocd-apps/dev/), [`argocd-apps/prod/`](argocd-apps/prod/) | One Application per thing that runs on that cluster. A cluster's root deploys every file in its folder. |
| [`aws-load-balancer-controller/`](aws-load-balancer-controller/), [`cert-manager/`](cert-manager/), [`external-secrets/`](external-secrets/), [`external-dns/`](external-dns/) | Each add-on's settings for its official Helm chart, shared by both clusters. `external-dns/<cluster>/` also holds the SecretStore and ExternalSecret that bring its Cloudflare token. |
| [`namespaces/`](namespaces/) | Each app namespace with its guardrails: quota, default limits, network policies, RBAC, Pod Security level and SecretStore. |
| [`bagel/`](bagel/) | The bagel app's values per environment: image tag, hostnames, replicas, the demo secret. They go on top of the chart's defaults in [bagel-helm-charts](https://github.com/Ziv-Vek/bagel-helm-charts). |

What runs where:

| Cluster | Add-ons | Namespaces and apps |
|---|---|---|
| `bagel-dev` | AWS Load Balancer Controller, cert-manager, External Secrets, external-dns, metrics-server | `dev` (`bagel-dev`), `staging` (`bagel-staging`) |
| `bagel-prod` | The same | `production` (`bagel-production`) |

## Start a cluster

After [bagel-terraform](https://github.com/Ziv-Vek/bagel-terraform) has installed ArgoCD, apply the cluster's root once, with kubectl pointed at that cluster:

```sh
kubectl apply -f argo/dev-root.yaml      # argo/prod-root.yaml on the prod cluster
```

From then on, ArgoCD deploys whatever is in the cluster's folder in `argocd-apps/`. The roots aren't in those folders, so a change to a root is applied the same way again.

**Repository access:** the repos are private, so ArgoCD reads them over SSH (`git@github.com:...`) with a read-only deploy key per repo and cluster, which bagel-terraform creates. That's why the Applications use SSH URLs.

## Order of a cluster's first sync

Sync waves order the root's Applications, lowest first. ArgoCD is set up to count an Application as healthy only when everything it deployed is healthy, so each wave really waits for the one before.

| Wave | Applications | Why this order |
|---|---|---|
| 1 | cert-manager, external-secrets, metrics-server | Controllers and their CRDs first |
| 2 | aws-load-balancer-controller, `namespace-*` | The controller's webhook certificate comes from cert-manager. The namespaces create SecretStores, which need External Secrets' CRDs. |
| 3 | `bagel-*`, external-dns | The app needs its namespace, its SecretStore and the Load Balancer Controller. external-dns only needs External Secrets' CRDs, but nothing waits on DNS, so it goes last: a Cloudflare problem can't hold up the apps. |

Every Application also retries a failed sync up to 10 times, waiting 10 seconds and doubling up to 5 minutes, about 30 minutes in all.

## Add-ons

| Add-on | Chart | Namespace | Notes |
|---|---|---|---|
| AWS Load Balancer Controller | `eks-charts/aws-load-balancer-controller` 3.7.0 | `kube-system` | Finds the VPC by its `Name` tag. Its AWS role comes through Pod Identity. Its webhook certificate comes from cert-manager. The service mutator webhook is off: no Service of type LoadBalancer is used. |
| cert-manager | `jetstack/cert-manager` v1.21.3 | `cert-manager` | Issues the Load Balancer Controller's webhook certificate and injects its CA into the webhook configurations. |
| External Secrets | `external-secrets` 2.15.0 | `external-secrets` | Its own role can only assume per-environment reader roles; each SecretStore names one. |
| external-dns | `external-dns` 1.24.0 | `external-dns` | See below. |
| metrics-server | `metrics-server` 3.14.0 | `kube-system` | Feeds the HPAs. |

The only per-cluster values are in each cluster's Applications: the cluster name and VPC tag for the controller, and external-dns's owner ID.

**Webhook certificates:** left to itself, the Load Balancer Controller's chart makes a new CA on every render, and ArgoCD renders more than once, so the certificate and the CA in the webhook configurations stopped matching on the first install. cert-manager now issues the certificate and injects the CA at runtime. External Secrets rotates its own certificates. Both Applications ignore the injected CA fields (`ignoreDifferences` with `RespectIgnoreDifferences`), so ArgoCD doesn't flag them as changed.

**external-dns** keeps one DNS-only record per public ALB, `origin-dev`, `origin-staging` or `origin-prod`, pointing at it (plus `argocd-dev` and `argocd-prod` for the internal ones). The names people use (`dev`, `staging`, the apex, `www`) belong to bagel-terraform and point at these.

- It reads only the `external-dns.kubernetes.io/hostname` annotation, which is on one Ingress per ALB (the web one), never the Ingress hosts, so it can't touch the public names.
- Its ownership TXT records have the `extdns-` prefix and the cluster as owner ID, so the two clusters never touch each other's records.
- Policy `sync`: removing the Ingress removes the record.
- Its Cloudflare token comes from Secrets Manager through External Secrets.

## Namespaces

| | `dev` | `staging` | `production` |
|---|---|---|---|
| Pod Security | `baseline` enforced, `restricted` as warnings | `restricted` enforced | `restricted` enforced |
| ResourceQuota (requests CPU / requests memory / memory limits / pods) | 500m / 512Mi / 1Gi / 6 | 1 / 1Gi / 2Gi / 10 | 1500m / 2Gi / 4Gi / 20 |
| LimitRange (per container) | Requests 50m CPU and 64Mi; memory limit 128Mi, unless set | same | same |
| NetworkPolicies | Deny all; allow the ALB's subnets on 8080, DNS to CoreDNS, and `role: loadtest` pods on 8080 | same | Deny all; ALB subnets on 8080, DNS |
| RBAC for the `bagel:developers` group | `view`, plus restart and scale Deployments | `view` | `view` |
| SecretStore `aws-secrets-manager` | Reads `dev/*` only | `staging/*` only | `production/*` only |

- **Quotas cap CPU requests, not CPU limits:** the pods have no CPU limit, so a CPU-limit quota would reject them.
- **`view` can't read Secrets,** and nobody in the group can write Ingresses (an Ingress can add rules to an ALB), SecretStores (one could name another environment's role) or Secrets.
- **The namespace label `elbv2.k8s.aws/pod-readiness-gate-inject: enabled`** makes a new pod count as ready only once the ALB sees it as healthy, so a rolling update never removes old pods before the ALB can use the new ones.
- **Namespaces carry `Prune=false,Delete=false`:** deleting or renaming an Application can't delete a whole namespace.

## The bagel app

`argocd-apps/<cluster>/bagel-<env>.yaml` deploys the `bagel` chart from bagel-helm-charts into the environment's namespace, with `bagel/values-<env>.yaml` on top.

| | dev | staging | production |
|---|---|---|---|
| Chart | `main`, so chart changes reach dev first | Tag `bagel-0.2.0` | Tag `bagel-0.2.0` |
| Hosts | `dev.bagelangle.com` | `staging.bagelangle.com` | `bagelangle.com`, `www.bagelangle.com` |
| Replicas | 1 each | HPA 2–3 each | HPA 2–6 each |
| Resources | From the [load test](https://github.com/Ziv-Vek/bagel/blob/main/docs/load-test.md): API 30m CPU and 72Mi, web 10m and 32Mi | The same | The same |
| Scale out at | — | API 540m per pod (about 700 requests/s), web 260m | The same |
| ALB | `bagel-dev-public` | `bagel-staging-public` | `bagel-prod-public` |
| Path | Visitor → ALB | Visitor → Cloudflare → ALB, like production | Visitor → Cloudflare → ALB |
| Who can reach it | Allowlisted addresses only (`bagel-dev-alb-allowlist`) | The team only: Cloudflare blocks every other address | Everyone |
| Demo secret | `dev/bagel/demo-secret`, refreshed every minute | `staging/bagel/demo-secret`, hourly | `production/bagel/demo-secret`, hourly |
| Sync | Automatic, prune, self-heal | Automatic, prune, self-heal | **Manual** |

- **Two sources:** the chart, and this repo as `ref: values`. That's how the chart, from one repo, gets a values file from another.
- **The image tag** is written by the bagel repo's CI: a push to `main` sets dev's tag, a `stag_*` tag sets staging's, and a `prod_*` tag sets production's. The same image moves through all three.
- **dev and staging aren't public,** each in its own way. dev's ALB security group admits only the team's allowlisted addresses (set in bagel-terraform), and its name is DNS-only. Staging is served exactly like production, through Cloudflare, so it's tested the way production is served; a Cloudflare WAF rule blocks it for anyone outside the team's addresses.
- **Proxied ALBs only take traffic through our Cloudflare zone:** staging's and production's security groups admit only Cloudflare's addresses, and the web ACL named in their Ingresses (`wafv2-acl-arn`) blocks any request without the secret header our zone adds (both set in bagel-terraform). In every case the controller opens the pods to the ALB (`manage-backend-security-group-rules`).
- **The Helm release is named `bagel`,** so the objects are `bagel-web` and `bagel-api` in every environment.

## Checks

CI ([`.github/workflows/validate.yaml`](.github/workflows/validate.yaml)) runs on every push and pull request:

- yamllint `--strict` on the whole repo;
- the bagel chart rendered with each `values-<env>.yaml` (it reads bagel-helm-charts with a read-only deploy key, the `HELM_CHARTS_DEPLOY_KEY` secret);
- kubeconform `-strict` on the Applications, the namespaces, the external-dns manifests and the renders, against Kubernetes' schemas and the CRD catalog.

The same check locally, from the repo root (PowerShell, or a macOS or Linux shell):

```sh
docker run --rm -v "${PWD}:/repo:ro" ghcr.io/yannh/kubeconform:v0.7.0 -strict -summary -ignore-filename-pattern values -schema-location default -schema-location "https://raw.githubusercontent.com/datreeio/CRDs-catalog/main/{{.Group}}/{{.ResourceKind}}_{{.ResourceAPIVersion}}.json" /repo/argo /repo/argocd-apps /repo/namespaces /repo/external-dns
```

To see what an app Application deploys, render the chart. From a folder holding both repos:

```sh
helm dependency build bagel-helm-charts/charts/bagel
helm template bagel bagel-helm-charts/charts/bagel -n dev -f bagel-argo-configs/bagel/values-dev.yaml
```

## Related repositories

| Repo | Role |
|---|---|
| [bagel](https://github.com/Ziv-Vek/bagel) | The app: the site, the API, their images, CI and promotion |
| [bagel-helm-charts](https://github.com/Ziv-Vek/bagel-helm-charts) | The Helm chart the bagel app is deployed from |
| [bagel-terraform](https://github.com/Ziv-Vek/bagel-terraform) | The AWS and Cloudflare infrastructure, including the clusters and ArgoCD, and the main README for the whole project |
