# AGENTS.md — Labs64.IO :: Helm Charts

Public Helm charts for deploying all Labs64.IO modules to Kubernetes. Each module has a standalone chart; all depend on `chart-libs` (shared library).

## Repository layout

| Path | Purpose |
|------|---------|
| `charts/auditflow/` | AuditFlow backend + transformer + sink |
| `charts/checkout/` | Checkout backend + UI (`ui.enabled`, templates prefixed `ui-*`) |
| `charts/payment-gateway/` | Payment gateway backend |
| `charts/reporting/` | Reporting: read API over ClickHouse and S3. No catalogue of its own: a deployment mounts it |
| `charts/customer-portal/` | Customer portal UI (no backend yet; `ui.enabled`, templates prefixed `ui-*`) |
| `charts/api-docs/` | Swagger UI aggregator (formerly `swagger-ui`) |
| `charts/authgateway/` | ForwardAuth OIDC/JWT verifier + shared Traefik middlewares (merged `authgateway-traefik` + `authgateway`; `fullnameOverride: authgateway` keeps the stable middleware-name prefix) |
| `charts/authz-pdp/` | Cerbos PDP — central authorization decision point (formerly `cerbos`) |
| `charts/preflight/` | Infrastructure readiness checks |
| `charts/chart-libs/` | Shared Helm library (all charts depend on this) |
| `helmfile.yaml.gotmpl` | Helmfile state — infra/monitoring/app releases for local + CI deployments |
| `justfile.versions` | The versions pinned outside the helmfile (Gateway API and Traefik CRD sets); imported by the `justfile`, bumped by Renovate |
| `overrides/` | Per-module values files for the different [Deployment Modes](#deployment-modes) below; `overrides/eso/` holds the local `ClusterSecretStore` + RBAC for External Secrets Operator |
| `labs64.io-docs/development/helm-charts-development.md` | Local development setup guide with architecture diagram |
| `labs64.io-docs/development/observability.md` | Canonical observability model for the whole ecosystem (infrastructure-owned instrumentation) |

## Critical guardrails

1. **Chart version always bumps** with any chart change (the generated `README.md` excepted — a README-only difference is docs regenerated after a bump and needs no republish), and so does every chart that vendors it: consumers of `chart-libs` move their pinned `chart-libs` dependency and bump, and the `labs64io-ecosystem` umbrella bumps whenever any chart it bundles does (its version is the ecosystem release number an operator pins per environment). `just bump <chart>` performs the whole cascade; chart CI enforces it (`just check-bumps`, `scripts/check-chart-version-bumps.py`).
2. **All module charts depend on `chart-libs`** — do not break this dependency.
3. **Credentials are Kubernetes Secrets** — never ConfigMaps for sensitive data. Enforced by
   `just lint-secrets` (`scripts/lint-configmap-secrets.py`) in chart CI: it renders every chart
   against default values *and* each `overrides/<chart>/values.*.yaml`, then walks the rendered
   ConfigMaps — including trees nested inside `applicationYaml`, which a template-level grep cannot
   see. False positives go in `scripts/configmap-secrets-allowlist.yaml` **with a stated reason**.
4. **Observability is infrastructure-owned** — toggle it via `observability.enabled` (env/annotation injection only); never add OTel SDK deps to services. See `labs64.io-docs/development/observability.md`.
5. **Local + CI deployments go through Helmfile** (`helmfile.yaml.gotmpl`, drives `just up`/`install-tools`/`install-apps`) — do not reintroduce raw per-tool `helm upgrade --install` calls into that path; AWS Staging / Prod installs the published umbrella chart with `charts/labs64io-ecosystem/values.aws.yaml` plus the operator's environment values, at the umbrella version pinned for that environment (see [Deployment Modes](#deployment-modes) below). `helmfile.yaml.gotmpl` is also the **only** place a third-party chart version, a Helm repository or a release's value layering is written — the `justfile` reads them from it (`just show-chart-version <release>`, `just install-tool <release>`); never add a version constant or a `helm repo add` list back to the `justfile`. The only versions kept outside the helmfile are the two CRD sets applied with `kubectl`; they live in `justfile.versions` (which the justfile imports), and `just check-pins` (run from `labs64.io-workspace`) fails if a `*_VERSION :=` constant reappears in the justfile.
6. **Secret management is unified via `externalSecrets.enabled`** on every chart with a `secret.yaml`: `false` (default) renders a plain `Secret` from `.Values.secrets.data`; `true` renders an `ExternalSecret` resolved through a `ClusterSecretStore` (local: `overrides/eso/cluster-secret-store.yaml`'s `kubernetes`-provider store; AWS Staging / Prod Environment: `aws-secretsmanager-cluster` with `externalSecrets.secretKey` naming the module's Secrets Manager entry, which the operator's environment values set, e.g. `<prefix>/<env>/<module>`). Same object shape everywhere — only the backing store differs. The API is `external-secrets.io/v1` — the ESO version is pinned in `helmfile.yaml.gotmpl`; any other install path must pin the same one (`check-version-pins.py --print-pins` in `labs64.io-workspace` lists it).
7. **Chart authoring checklist** (`just lint-authoring` / `scripts/lint-chart-authoring.py`, chart CI) — four rules, each a running gate, not prose:
   - No module chart may declare `kind: Ingress` directly — only `chart-libs.gateway-routes` may (it hard-fails the render if a non-public route would be served through it, since Ingress has no ForwardAuth/Cerbos equivalent).
   - Every `subPath` volume mount must be in `scripts/chart-authoring-allowlist.yaml` with a reason — a subPath mount does not receive live ConfigMap/Secret updates (no kubelet periodic sync).
   - Every long-running container in a rendered Deployment (its containers and any native-sidecar init container, `restartPolicy: Always`) needs both a `livenessProbe` and a `readinessProbe`, each with `periodSeconds > 0` and `failureThreshold > 0`. An init container that runs to completion takes none: Kubernetes rejects probes on it.
   - Every chart with a long-running workload (backend and/or UI) must declare a `networkPolicy` (or `ui.networkPolicy`) key, and its egress rules must never be an allow-all — see the network-policy guardrails (7 and 9) in the workspace `AGENTS.md`. Umbrella charts (no workload of their own) and one-shot Job charts (e.g. `preflight`, which needs broad connectivity by design) are exempt.
8. **Never render an image reference by hand** — always
   `{{ include "chart-libs.image" (dict "imageRoot" .Values.<path>.image "context" $) }}`, including
   inside `extraContainers` strings. Precedence is digest → explicit tag → `.Chart.AppVersion`, so
   setting `image.digest` (`sha256:<64 hex>`, validated at render) pins the deployment to exact
   content. Neither Docker Hub nor GHCR can enforce tag immutability, so the digest is the only
   deployment identity that cannot be moved out from under a running workload — the published charts
   carry the release digests (see Release propagation), so an environment pins one by pinning the
   umbrella version; local dev keeps using tags.
   Third-party images pinned in a chart's `values.yaml` (Cerbos in `authz-pdp`) carry a
   `# renovate-digest: ... version=<tag>` annotation above the key: the digest wins over the tag, so
   Renovate moves the annotated version and the digest together and `just check-pins`
   (run from `labs64.io-workspace`) fails when the annotation and `appVersion` differ.

## Deployment Modes

| Mode | File pattern | Use case |
|---------|-------------|----------|
| Local Development | `overrides/<module>/values.local.yaml` | Dev cluster with shared toolset via Helmfile (`just up`) |
| AWS Staging / Prod Environment | `charts/labs64io-ecosystem/values.aws.yaml` + your environment values | Umbrella chart on EKS against managed RDS / ElastiCache / Amazon SQS (AuditFlow's broker; Amazon MQ with `auditflow.applicationYaml.auditflow.broker.type=rabbitmq`) |
| AWS identity provider | `overrides/keycloak/values.yaml` + `values.aws.yaml` + `realm.base.json` (+ `realm.test-fixtures.json` in development environments only, + one machine client per `labs64io.serviceClients` entry) + your environment values | Upstream `codecentric/keycloakx` release in `tools`, installed before the umbrella chart — third-party charts are consumed from their publisher, never wrapped in a Labs64 chart |
| AWS gateway | `overrides/traefik/values.aws.yaml` + your environment values (served namespaces, VPC CIDR) | Upstream `traefik/traefik` release in `tools`, installed before the umbrella chart, whose `values.aws.yaml` keeps the bundled Traefik off. Providers and RBAC are scoped to the served namespaces; the chart's cluster-wide Secret access is replaced (see the file's header) |
| AWS metrics collector | `overrides/opentelemetry/values-collector.aws.yaml` + your environment values (IAM role, remote-write endpoint, egress) | Upstream `opentelemetry-collector` release in `monitoring`, its own release: scrapes the modules' `/actuator/prometheus` and remote-writes to Amazon Managed Service for Prometheus. Same scrape selection and `job` label as the local collector |
| Users' Own Infrastructure (BYO Infra) | `overrides/<module>/values.prod-example.yaml` | Copy & adapt for your own infrastructure and external services |

Infrastructure is decoupled from application charts — no module chart bundles RabbitMQ/PostgreSQL/Redis
as a dependency anymore; every app connects to externally-provisioned infra via `applicationYaml`
(defaults point at the shared `tools`-namespace services). There is no "standalone, bundled-infra"
profile — evaluate a single module against the shared local toolset (`just install-tools`) instead.

## Build, run, test

`just` lists the recipes by group; from the workspace the same recipes are `just helm-charts <recipe>`. The justfile
follows the ecosystem convention (`labs64.io-docs/development/justfiles.md`): settings and variables in `justfile`, every
recipe in `just/<group>.just` (`local-stack`, `local-apps`, `local-tools`, `charts`, `quality-gates`, `setup`).

```bash
just ci                      # what the pull-request check (labs64io-lint-charts.yml) runs: run it before pushing
just up                      # k3d cluster + registry + all modules (Helmfile-driven)
just up-otel                 # + monitoring stack, observability enabled
just reset                   # uninstall apps/monitoring/tools, keep the cluster
just down                    # delete the k3d cluster
just install-app auditflow   # install/reinstall a single module (its helmfile release)
just install-tool postgresql # (re)install one core/monitoring tool (its helmfile release; traefik, grafana… included)
just bump auditflow          # bump a chart and every chart that vendors it
just generate-all            # regenerate chart README + values.schema.json
```

A new gate is a recipe in `just/quality-gates.just`, added to `ci` and called from the workflow as `just <recipe>`:
the workflow never repeats a command, so a local `just ci` and the pull-request check cannot drift.

## Release propagation

A module release does not update its chart by hand. The publish workflow reports each
image's digest, dispatches `module-released` to this repo, and
`.github/workflows/labs64io-chart-image-update.yml` opens a PR that pins the digests:

```
module release  →  docker-publish.yml (digest)  →  chart-update-dispatch.yml
                →  labs64io-chart-image-update.yml  →  scripts/update-chart-images.py  →  PR
                →  (merge) chart-releaser publishes module chart + umbrella
                →  operators move their environments to the new umbrella version
```

What the updater guarantees, and why you should not hand-edit around it:

- **All-or-nothing.** Every first-party (`labs64/…`) image in the chart must be pinned in
  one go — a chart's images share one `appVersion`, so a partial pin deploys a mix no
  release ever validated. Third-party wrappers (swagger-ui, cerbos) are exempt.
- **Chart version always bumps** when anything changes, because `chart-releaser` runs with
  `skip_existing: true` and would silently not republish otherwise.
- **The umbrella bumps with it.** `labs64io-ecosystem` vendors the module chart at package
  time, so the same PR bumps the umbrella's version; publishing it is what makes the
  release installable. Operators then move their environments to the new umbrella
  version.
- **The package must be self-contained.** `charts/*/charts/` is gitignored and
  chart-releaser only packages the charts that changed, so without an explicit
  `helm dependency build` of every chart the umbrella ships unchanged module charts
  *without* `chart-libs` (installs then fail with `no template "chart-libs.…"`). The
  release workflow builds all dependencies first and gates on
  `scripts/check-packaged-chart.py`; run it locally with `just check-package`. A
  published version is immutable, so a broken one is only ever superseded by a new bump.
- **Idempotent.** Replaying a release event is a no-op, so a redelivered dispatch cannot
  inflate the chart version.
- **Comments survive.** Edits are line-level; a PyYAML round-trip would strip every `# --`
  helm-docs annotation in `values.yaml`.
- **Merged by the pipeline, not by hand.** The module release was the decision; the PR only carries
  its digests. `labs64io-chart-update-merge.yml` (`scripts/merge-chart-update-pr.py`) wakes up when
  `Lint Charts` or `Published Chart E2E` completes and squash-merges the PR when both succeeded on its
  current head and master has not moved under it; the merge pins that head. Not GitHub auto-merge on
  a ruleset with required checks, on purpose: both workflows are path-filtered, and a required check
  that does not run blocks every PR outside `charts/**`. It merges as `CHART_UPDATE_TOKEN` — a push made
  with `GITHUB_TOKEN` starts no workflow, so chart-releaser would never publish the merged version. Stop
  it without a commit by setting the repository variable `CHART_UPDATE_AUTOMERGE` to `false`.
- **Conflicts are regenerated, never resolved.** Modules released together each get a PR from the
  same master, and each rewrites the umbrella's version, README badge and `Chart.lock`. The PR body
  carries the release event as a hidden comment; when a push to `master` changes a file a
  `chart-update` PR also changes, `labs64io-chart-update-refresh.yml`
  (`scripts/refresh-chart-update-prs.py`) replays that event through the updater, which rebuilds the
  PR on the current master under its stable branch name. Do not merge `master` into a chart-update
  branch by hand — the umbrella version would be bumped to a number the other PR already took. A
  PR opened before the marker existed is reported and left alone: replay it with the updater's
  `workflow_dispatch`. The updater's own concurrency stays **per chart**: a group keeps only one
  pending run, so a single group for all charts would drop the middle one of three simultaneous
  releases.

Replay or pin by hand with `just update-chart-images <chart> <version> --image repo@sha256:…`
(repeat `--image` per image), or re-run the workflow via `workflow_dispatch`.

Requires `CHART_DISPATCH_TOKEN` (a PAT with `contents: write` here) on the module repo, and
`CHART_UPDATE_TOKEN` here. Without the first, releases still succeed and print the exact `gh api`
command to run manually. Without the second the PR is still opened, with `GITHUB_TOKEN`, and the
updater warns: chart CI does not run on it without a manual approval, and it is not merged.

`CHART_UPDATE_TOKEN` is a repository secret of this repository only: a fine-grained PAT whose
resource owner is the `Labs64` organisation, with **repository access limited to
`Labs64/labs64.io-helm-charts`** and the repository permissions **Contents** and **Pull requests**,
both *Read and write* (Metadata read is added by GitHub; everything else stays *No access*). Its owner
must be able to push to this repository: the PR and the merge are made as that account, which is also
why chart CI starts without an approval (GitHub holds back only workflows of contributors who are
not collaborators). It is not `CHART_DISPATCH_TOKEN`, which lives on the module repositories and
can only send the event. Rotate it before it expires: create a new token the same way and replace the
secret's value. To check one, `gh api repos/Labs64/labs64.io-helm-charts --jq .permissions.push` with it as
`GH_TOKEN` must print `true`; the updater also warns, on every run, while the secret is missing.

## Where to make common changes

| Goal | Where |
|------|-------|
| Module templates | `charts/<module>/templates/` |
| Shared Helm helpers | `charts/chart-libs/templates/` |
| Default values | `charts/<module>/values.yaml` |
| Local dev overrides | `overrides/<module>/values.local.yaml` |
| Pinned third-party chart versions, Helm repositories | `helmfile.yaml.gotmpl` (the only place; Renovate bumps them) |
| CRD versions applied outside Helm (Gateway API, Traefik CRDs) | `justfile.versions` (the justfile imports it; Renovate bumps it) |
| CLI tool versions (helm, helmfile, plugins, helm-docs) | `labs64.io-workspace/tool-versions.env` |
| Bump a chart (+ everything vendoring it) | `just bump <chart> [patch\|minor\|major]` |
| Release digest propagation | `scripts/update-chart-images.py` + `.github/workflows/labs64io-chart-image-update.yml` |
| Observability wiring / collector pipelines | `labs64.io-docs/development/observability.md` + `overrides/opentelemetry/` |
| A `just` recipe (add, change, rename) | `just/<group>.just` per `labs64.io-docs/development/justfiles.md`; a renamed one keeps a failing stub in `just/renamed.just` |

## Working rules for every change

- Judge the change against the **Quality bar for every change** in `labs64.io-workspace/AGENTS.md` (stability of the ecosystem, no regression, no network surprises, performance, HA and resilience, testability, maintainability), and say in the pull request how each applies, or why it does not.
- Every pull request is assigned to its author and added to the `Labs64.IO` GitHub Project (`labs64.io-workspace/AGENTS.md`, "Pull requests").
- Before you push: `just ci` (what the pull-request check runs); and `just check-pins` from `labs64.io-workspace` when you touch a pin. A published chart version is immutable and is what operators run: a change that works only on a fresh install, or that changes a values or secret key without a deprecation path, is a regression for every existing environment.
