# Project guidelines: Argo CD deployment repo (strateraio/devops/argocd-deployment)

This repository is an Argo CD GitOps source that defines Applications for multiple services across environments (prod, qa). It primarily consumes remote Helm charts (pinned versions) and supplies per‑service values plus additional Kubernetes resources colocated in the repo.

The notes below are tailored for an engineer familiar with Kubernetes, Helm, Gateway API/Ingress, and Argo CD multi‑source Applications.


## Build/Configuration specifics

- Argo CD Applications
  - Multi‑source Applications are used everywhere: one source for the remote Helm chart; a second source (this repo) provides values and extra manifests.
  - Pin chart versions and keep them in sync with the values structure expected by the chart.
  - Typical Application shape (example: orchestration-service‑web):
    - Chart: base-deployment from GitLab package registry: https://gitlab.com/api/v4/projects/48837191/packages/helm/stable
    - targetRevision: 0.7.4 (pinned)
    - valueFiles: $values/deployments/<env>/manifests/<svc>/values.yaml and values-override.yaml
    - Extra manifests path: deployments/<env>/manifests/<svc>/extra (same repo, ref: values)
    - Annotation argocd.argoproj.io/manifest-generate-paths points to the extra/ folder, so Argo CD includes those resources in generate/diff.

- Directory layout (repo conventions)
  - deployments/
    - prod/
      - apps/*.yml → Argo CD Application CRs for prod
      - manifests/<service>/
        - values.yaml → main values for the remote chart
        - values-override.yaml → environment-specific overrides
        - extra/ → additional K8s resources (e.g., ExternalSecret, HTTPRoute/GRPCRoute, Ingress, ServiceMonitor, etc.)
    - qa/ → same structure for QA environment
  - Some services also include embedded helm subcharts (e.g., orchestration-service-collector/base-cronjob) for specialized resources like CronJobs.

- Remote charts used (examples; pinned)
  - base-deployment (GitLab registry): 0.7.4 — used by most services.
  - traefik (traefik.github.io/charts): v33.0.0 — Traefik Gateway API controller.
  - grafana (grafana.github.io/helm-charts): 9.2.7

- Namespaces (destination)
  - Most prod apps -> namespace: assbt-prod
  - Observability: e.g., grafana -> metrics
  - QA apps go to the QA namespace(s) defined per Application manifest.

- Secrets
  - Image pull: kubernetes.io/dockerconfigjson secret named gitlab-registry-credentials
  - App/runtime secrets: managed via External Secrets Operator
    - Examples under deployments/prod/manifests/*/extra/es-*.yaml
    - SecretStore typically: external-secret-assbt-prod (adjust per env)
    - Targets often write to names expected by the Helm chart values (e.g., merchants-app-credentials, redpanda-credentials, milvus-* users)

- Networking & routing
  - Traefik Gateway API is used for edge routing in prod via HTTPRoute/GRPCRoute objects under extra/
  - Some services still use classic Ingress with ALB annotations (see merchants-backend values.yaml ingressPrimary block)

- Observability
  - Prometheus server is deployed from this repo; scrape annotations are set on services (prometheus.io/scrape/port/path) in values.yaml where needed.


## Testing: configure, run, extend

This repo doesn’t ship application code; our tests focus on structural validation of Argo CD Application manifests and referential integrity to values/extra files.

The following minimal, dependency-free shell test validates that:
- All Application YAMLs exist and declare the correct apiVersion/kind
- The repo-referenced extra/ paths exist
- All $values/* references in valueFiles exist

Run from the repo root:

- One-liner (temporary file not required):
  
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

- Example output from a run on 2025-09-22:
  
  Checking deployments/prod/apps/crawlab-mng.yml
  Checking deployments/prod/apps/crawlab-mongodb.yml
  Checking deployments/prod/apps/crawlab-wkr-0.yml
  Checking deployments/prod/apps/crawlab-wkr-1.yml
  Checking deployments/prod/apps/deduplication-service.yml
  Checking deployments/prod/apps/gliner-service.yml
  Checking deployments/prod/apps/grafana-ui.yml
  Checking deployments/prod/apps/kminion.yml
  Checking deployments/prod/apps/merchants-backend.yml
  Checking deployments/prod/apps/merchants-frontend.yml
  Checking deployments/prod/apps/milvus.yml
  Checking deployments/prod/apps/orchestration-service-collector.yml
  Checking deployments/prod/apps/orchestration-service-taskiq-worker.yml
  Checking deployments/prod/apps/orchestration-service-web.yml
  Checking deployments/prod/apps/prometheus-server.yml
  Checking deployments/prod/apps/redis.yml
  Checking deployments/prod/apps/redpanda.yml
  Checking deployments/prod/apps/sentence-transformer-service.yml
  Checking deployments/prod/apps/traefik.yml
  Checking deployments/qa/apps/merchants-backend.yml
  Checking deployments/qa/apps/merchants-frontend.yml
  All checks passed.

Guidelines for adding new tests:
- Extend the script to assert presence of keys needed by the base-deployment chart, for example under manifests/*/values.yaml:
  - image.repository and image.tag
  - nameOverride
  - service.port (or expected service block for your chart)
  - prometheus scrape annotations if the service exposes metrics
- If Helm CLI is available, you can add a template render smoke test (no cluster required):
  - helm repo add libersave https://gitlab.com/api/v4/projects/48837191/packages/helm/stable
  - helm repo update
  - helm template test ./ --dependency-update \
      --repo https://gitlab.com/api/v4/projects/48837191/packages/helm/stable \
      --namespace <ns> \
      base-deployment --version 0.7.4 \
      -f deployments/<env>/manifests/<svc>/values.yaml \
      -f deployments/<env>/manifests/<svc>/values-override.yaml
  - Then pipe to kubeconform or kubeval if available for schema checks.

Note: The repo intentionally avoids committing generated manifests. Tests should operate on source YAMLs, values, and chart metadata.


## Additional development information

Conventions and tips:
- Use values.yaml for stable, service-level configuration and values-override.yaml for environment-specific overrides only. Keep overrides minimal and explicit.
- When you add resources under extra/, update the Application annotation argocd.argoproj.io/manifest-generate-paths to include that folder so Argo CD accounts for them during diff/sync.
- For multi-source Applications, keep the $values path references aligned with the actual filesystem paths. The testing script above enforces this.
- Secrets should be provisioned via ExternalSecret objects whenever possible; avoid inline Secret manifests unless strictly necessary.
- Pin chart versions to avoid surprise changes. Upgrade charts in a separate PR and validate diffs with argocd app diff (against a staging/QA cluster) before promoting to prod.
- Promotion flow suggestion:
  1) Land changes under deployments/qa/* and validate in QA
  2) Copy/port the minimal delta into deployments/prod/* (values-override.yaml typically), update image tags, and retest
- Networking with Traefik Gateway API:
  - HTTPRoute/GRPCRoute objects live in extra/
  - Ensure the Gateway (class/refs) exists in the target cluster and routes reference the correct hostname(s)
- Observability:
  - Prometheus scrape annotations are present in several values.yaml files; align ports/paths with the service exposing metrics.
  - Grafana lives in the metrics namespace; any new dashboards or datasources managed elsewhere should be wired in via extra/ or via the chart’s values when appropriate.

Troubleshooting check-list:
- Argo CD shows missing resources under Application? Confirm manifest-generate-paths and the extra/ path.
- Helm values not applied? Ensure the $values paths match the intended env folder and that the values file keys match the chart’s schema.
- Image pull failures? Confirm gitlab-registry-credentials exists in the destination namespace and ServiceAccount is configured to use it (imagePullSecrets in values).
- Secrets unresolved? Validate ExternalSecret objects exist, SecretStore names match the cluster, and remote secret keys (key/property/version) are correct.
- Chart fetch errors? Verify repoURL reachability and credentials (if required). Keep targetRevision pinned.


## Clean working practice for tests in this repo

- Keep the repo clean of ephemeral tooling. If you need a helper script to run locally, prefer a here‑doc or one‑liner as shown above, or add it under a private path and remove it before committing.
- In CI, prefer lightweight checks (grep/sed/awk) to avoid adding language/runtime dependencies.
