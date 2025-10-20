# Argo CD GitOps Deployment Repository

This repository is the GitOps source for deploying and operating multiple services across environments using Argo CD. It defines Argo CD Applications that consume remote Helm charts (pinned versions) and provides per‑service Helm values along with additional Kubernetes resources co‑located in this repo.

The repo is environment‑scoped (prod, qa) and uses Argo CD multi‑source Applications:
- Source A: remote Helm chart (pinned targetRevision)
- Source B: this repository (values and extra manifests)

Argo CD renders the chart with the provided values and also includes additional resources from the `extra/` folder for each service.


## Detected stack
- Type: Infrastructure as Code (YAML)
- Orchestration: Kubernetes
- GitOps: Argo CD (Applications in deployments/*/apps)
- Packaging: Helm charts (remote);
  - Common chart: base-deployment from GitLab Helm registry
  - Others: traefik (Gateway API controller), grafana, prometheus, etc.
- CI: GitLab CI (`.gitlab-ci.yml` runs yamllint and a yq-based validation)
- No application runtime/language in this repo (values + manifests only)


## Repository layout
- deployments/
  - prod/
    - apps/*.yml → Argo CD Application CRs for prod
    - manifests/<service>/
      - values.yaml → main values for the remote chart
      - values-override.yaml → environment-specific overrides
      - extra/ → additional K8s resources (e.g., ExternalSecret, HTTPRoute/GRPCRoute, Ingress, ServiceMonitor, etc.)
  - qa/
    - apps/*.yml → Argo CD Application CRs for QA
    - manifests/<service>/ (same structure as prod)

Examples in this repo:
- Traefik (Gateway API) → `deployments/prod/apps/traefik.yml` with values under `deployments/prod/manifests/traefik/`
- Merchants services, Milvus, Redpanda, Prometheus, Grafana, etc.


## How it works (multi‑source Applications)
Each Argo CD Application points to:
1) a remote Helm chart with a pinned version; and
2) a path in this repo that provides the values files and any extra Kubernetes resources.

A typical Application (excerpt):
- chart: base-deployment
- targetRevision: 0.7.x (pinned)
- helm.valueFiles:
  - `$values/deployments/<env>/manifests/<svc>/values.yaml`
  - `$values/deployments/<env>/manifests/<svc>/values-override.yaml`
- extra manifests path: `deployments/<env>/manifests/<svc>/extra`
- annotation: `argocd.argoproj.io/manifest-generate-paths` includes the extra folder so Argo CD accounts for those resources during diff/sync.

See concrete examples under `deployments/*/apps/*.yml`.


## Requirements / prerequisites
- A Kubernetes cluster and kubectl access.
- Argo CD installed in the cluster and configured with access to this repo.
- Optional but recommended locally:
  - bash, grep/sed/awk
  - yamllint (for YAML linting)
  - yq (for YAML validation used in CI)
  - helm CLI (for optional local template smoke tests)
- External Secrets Operator installed in the cluster if you use the ExternalSecret resources in `extra/`.
- Access to the referenced Helm repositories and container registries.


## Setup and usage
1) Clone the repository.

2) Validate the structure locally (quick check):
   - Use the dependency-free test in the Tests section below to validate Application manifests and $values references.

3) Bootstrap into Argo CD (one of the following):
   - Apply a specific Application manifest directly (bootstraps that app):
     - `kubectl apply -n argocd -f deployments/prod/apps/<app>.yml`
   - Or import these Application YAMLs via the Argo CD UI/CLI.

4) Sync in Argo CD:
   - `argocd app sync <app-name>` (optional; can also rely on automated sync if enabled in spec.syncPolicy)

5) Make changes by editing values and extra manifests under `deployments/<env>/manifests/<svc>/` and committing them. Argo CD will reconcile according to your app configuration.

Notes:
- Pin chart versions (targetRevision) to avoid unintended changes.
- Keep environment-specific changes in values-override.yaml minimal and explicit.
- When you add resources under `extra/`, ensure the Application annotation `argocd.argoproj.io/manifest-generate-paths` includes that folder.


## Adding or updating a service
1) Choose the chart and pin its version in the Application manifest under `deployments/<env>/apps/`.
2) Create or update `deployments/<env>/manifests/<svc>/values.yaml` with stable service config.
3) Put environment-specific overrides in `values-override.yaml`.
4) Add any extra resources under `extra/` (e.g., ExternalSecret, HTTPRoute/GRPCRoute, Ingress, ServiceMonitor).
5) Ensure the Application has:
   - `sources[0]` pointing to the remote chart and valueFiles referencing `$values/...` paths;
   - `sources[1]` pointing to `deployments/<env>/manifests/<svc>/extra` with `ref: values`;
   - The `argocd.argoproj.io/manifest-generate-paths` annotation covers the `extra/` folder.
6) Run the tests below and check CI.
7) Promote changes from QA to prod by copying only the minimal delta (usually the overrides and image tags).


## Networking and routing
- Traefik Gateway API is used in prod via HTTPRoute/GRPCRoute objects under `extra/`.
- Some services still use classic Ingress with ALB annotations (see `ingressPrimary` blocks in values files like `merchants-backend`).
- Ensure the required Gateway (class/refs) exists in the target cluster and routes reference the correct hostnames.


## Observability
- Prometheus server is deployed from this repo.
- Services expose metrics via annotations in values.yaml (e.g., `prometheus.io/scrape`, `prometheus.io/port`, `prometheus.io/path`).
- Grafana is typically deployed into a metrics namespace; any dashboards/datasources can be managed via extra/ or chart values when appropriate.


## Secrets and environment variables
This repo avoids embedding app secrets directly. Instead, External Secrets Operator resources under `extra/` fetch from a backing SecretStore and write to in-cluster Secrets expected by the charts.

Examples from this repo (non-exhaustive):
- SecretStore names per env (example): `external-secret-assbt-prod` (see ExternalSecret specs).
- Image pull secret: `gitlab-registry-credentials` (referenced in values via `imagePullSecrets`).
- Per-service secrets written by ExternalSecret and referenced in values via `existedSecret` or other chart keys (e.g., `merchants-app-credentials`, `redpanda-credentials`, `milvus-*`).

TODOs:
- Document all SecretStore names used for each environment (prod/qa).
- Enumerate all ExternalSecret remoteRef keys/properties and the target in-cluster secret names expected by each chart.


## CI/CD
GitLab CI is configured in `.gitlab-ci.yml` with two jobs:
- yaml-lint: uses yamllint to lint all YAML files (config via `.yamllint.yml` if present).
- yaml-validate: uses `yq` to ensure `values*.yaml` are parseable.

To run similar checks locally:
- yamllint: `yamllint -c .yamllint.yml .` (install with `pip install yamllint`)
- yq validation: `find deployments/*/manifests -name "values*.yaml" -type f -exec yq '.' {} \; > /dev/null`


## Tests
Minimal dependency-free structural validation (run from repo root):
```
bash -euo pipefail -c '
  shopt -s nullglob; ROOT=$(pwd);
  failures=0;
  for d in deployments/prod/apps deployments/qa/apps; do
    [[ -d "$d" ]] || continue;
    for f in "$d"/*.yml; do
      [[ -e "$f" ]] || continue; echo "Checking $f";
      grep -q "^apiVersion: argoproj.io/v1alpha1" "$f" || { echo "  [FAIL] apiVersion"; failures=$((failures+1)); };
      grep -q "^kind: Application" "$f" || { echo "  [FAIL] kind"; failures=$((failures+1)); };
      grep -q "^  sources:" "$f" || { echo "  [FAIL] sources"; failures=$((failures+1)); };
      # validate path: .../extra exists
      while read -r p; do p=$(echo "$p" | sed -E "s/^[[:space:]]*path:[[:space:]]*//"); [[ -d "$ROOT/$p" ]] || { echo "  [FAIL] path $p"; failures=$((failures+1)); }; done < <(grep -E "^[[:space:]]+path: deployments/.*/manifests/.*/extra" "$f" || true);
      # validate $values references
      while read -r vf; do vf=${vf#- $values/}; [[ -f "$ROOT/$vf" ]] || { echo "  [FAIL] values $vf"; failures=$((failures+1)); }; done < <(grep -E "^[[:space:]]+- \\$values/" "$f" || true);
    done; done;
  [[ $failures -eq 0 ]] && echo "All checks passed." || { echo "$failures failure(s)."; exit 1; }
'
```

Optional Helm smoke test (if helm CLI is available):
- Add the Helm repo: `helm repo add libersave https://gitlab.com/api/v4/projects/48837191/packages/helm/stable`
- Update: `helm repo update`
- Template a service (example):
  - `helm template test ./ --dependency-update \
      --repo https://gitlab.com/api/v4/projects/48837191/packages/helm/stable \
      --namespace <ns> \
      base-deployment --version 0.7.4 \
      -f deployments/<env>/manifests/<svc>/values.yaml \
      -f deployments/<env>/manifests/<svc>/values-override.yaml`
- Optionally pipe to kubeconform/kubeval if available for schema checks.


## Conventions and tips
- Put stable service-level config in `values.yaml`; keep `values-override.yaml` limited to environment deltas.
- Keep chart versions pinned and upgrade in a separate change, validating diffs via `argocd app diff` against a staging/QA cluster before promoting to prod.
- When adding `extra/` resources, update the Application annotation `argocd.argoproj.io/manifest-generate-paths` accordingly so Argo CD includes them.
- Do not commit generated manifests; tests should operate on source YAMLs, values, and chart metadata.


## Project structure (excerpt)
- deployments/
  - prod/
    - apps/
      - crawlab-*.yml
      - merchants-*.yml
      - milvus.yml, redis.yml, redpanda.yml, prometheus-server.yml, grafana-ui.yml, traefik.yml, etc.
    - manifests/
      - <service>/
        - values.yaml
        - values-override.yaml (optional)
        - extra/
          - ExternalSecret, HTTPRoute/GRPCRoute, Ingress, etc.
  - qa/
    - apps/
      - merchants-*.yml (example)
    - manifests/
      - <service>/ (mirrors prod layout)


## License
TODO: Add a LICENSE file and specify the project license. If an internal/private repository, clarify usage and redistribution terms.
