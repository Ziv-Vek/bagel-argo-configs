# bagel-argo-configs

What runs in each Kubernetes cluster of the Bagel Angle project, in the form ArgoCD reads. Each cluster runs its own ArgoCD, and a change reaches a cluster only through a commit here.

## Layout

| Folder | What it holds |
|---|---|
| [`argo/`](argo/) | Each cluster's root Application. It points the cluster's ArgoCD at the cluster's folder in `argocd-apps/`. |
| [`argocd-apps/dev/`](argocd-apps/dev/) | One Application per thing that runs on the dev cluster. The dev root deploys every file in this folder. |
| [`bagel/`](bagel/) | The bagel app's values per environment: image tag, hostnames, the demo secret. They go on top of the chart's defaults in [bagel-helm-charts](https://github.com/Ziv-Vek/bagel-helm-charts). |

## Start a cluster

After [bagel-terraform](https://github.com/Ziv-Vek/bagel-terraform) has installed ArgoCD, apply the cluster's root once, with kubectl pointed at that cluster:

```sh
kubectl apply -f argo/dev-root.yaml
```

From then on, ArgoCD deploys whatever is in `argocd-apps/dev/`. The root itself isn't in that folder, so a change to `argo/dev-root.yaml` is applied the same way again.

## The bagel app

[`argocd-apps/dev/bagel-dev.yaml`](argocd-apps/dev/bagel-dev.yaml) deploys the `bagel` chart from bagel-helm-charts into the `dev` namespace, with [`bagel/values-dev.yaml`](bagel/values-dev.yaml) on top.

- **Two sources:** the chart, and this repo as `ref: values`. That's how the chart, from one repo, gets a values file from another: `$values/bagel/values-dev.yaml`.
- **Dev follows the chart's `main` branch,** so a chart change reaches dev first.
- **The Helm release is named `bagel`,** so the objects are `bagel-web` and `bagel-api`.

## Sync

The root and `bagel-dev` sync automatically, delete what was removed from Git, and undo changes made outside Git (self-heal).

`bagel-dev` also retries a failed sync up to 10 times, waiting 10 seconds and doubling up to 5 minutes, about 30 minutes in all. Something that isn't ready yet, such as the namespace or the External Secrets CRDs, delays the sync instead of failing it.

## Check locally

The Applications are checked against ArgoCD's schema with [kubeconform](https://github.com/yannh/kubeconform). `-strict` also fails on misspelled fields. From the repo root (PowerShell, or a macOS or Linux shell):

```sh
docker run --rm -v "${PWD}:/repo:ro" ghcr.io/yannh/kubeconform:v0.7.0 -strict -summary -schema-location default -schema-location "https://raw.githubusercontent.com/datreeio/CRDs-catalog/main/{{.Group}}/{{.ResourceKind}}_{{.ResourceAPIVersion}}.json" /repo/argo /repo/argocd-apps
```

To see what `bagel-dev` deploys, render the chart with the dev values. From a folder holding both repos:

```sh
helm dependency build bagel-helm-charts/charts/bagel
helm template bagel bagel-helm-charts/charts/bagel -n dev -f bagel-argo-configs/bagel/values-dev.yaml
```

## Related repositories

| Repo | Role |
|---|---|
| [bagel](https://github.com/Ziv-Vek/bagel) | The app: the site, the API, their images and CI |
| [bagel-helm-charts](https://github.com/Ziv-Vek/bagel-helm-charts) | The Helm chart the bagel app is deployed from |
| [bagel-terraform](https://github.com/Ziv-Vek/bagel-terraform) | The AWS and Cloudflare infrastructure, including the clusters and ArgoCD |
