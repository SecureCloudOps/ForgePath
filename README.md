# ForgePath v2

[![Validation](https://github.com/SecureCloudOps/ForgePath/actions/workflows/validation.yml/badge.svg?branch=main)](https://github.com/SecureCloudOps/ForgePath/actions/workflows/validation.yml?query=branch%3Amain)

ForgePath gives application developers a repeatable path from a FastAPI service
request to deployment, with built-in security checks and failure containment,
demonstrated in a local platform-engineering lab.

## At a glance

| Area | Summary |
| --- | --- |
| Problem and users | Application developers need a service delivery path that supplies security, deployment, and recovery controls without requiring them to author Kubernetes manifests. |
| Engineering scope | Platform architecture, Backstage self-service, service generation, supply-chain checks, GitOps delivery, policy enforcement, SLOs, and incident exercises. |
| Core technology | Python / FastAPI, TypeScript / Backstage, GitHub Actions, Docker, Kubernetes / Kind, Helm, Argo CD / Rollouts, Prometheus, OPA / Kyverno, Trivy, Syft, and Cosign. |
| Recorded outcome | **127.114s from local request to Healthy service**; a separate defective-canary exercise contained the candidate at **1 of 20 replicas (5%)**. [Results and limitations](#results-and-limitations) |
| Project environment | Local reference / portfolio lab: one template, one service, disposable Kind clusters, and synthetic traffic. No operated production application is claimed. |

## Architecture

```mermaid
flowchart LR
  backstage["Developer request<br/>Backstage + renderer"] --> gates["Tests · scans · policy<br/>Signed OCI artifact"]
  gates -->|reviewed digest| git["Git desired state"]
  git --> rollout["Argo CD<br/>Argo Rollouts"]
  rollout --> kyverno["Kyverno<br/>admission"]
  kyverno --> service["Kubernetes workload"]
  service -->|metrics| prometheus["Prometheus SLOs"]
  prometheus -->|analysis| rollout
  service -. "read-only status" .-> backstage
  rollout -. "abort + evidence" .-> recovery["Human-approved<br/>Git recovery"]
  recovery --> git
```

- **Delivery:** Backstage validates the request and uses the shared renderer.
  Validation and artifact tooling produce an image digest, SBOM, provenance,
  and signature. Git holds the reviewed digest; Argo CD reconciles it and
  Kyverno enforces admission policy.
- **Feedback:** Prometheus scrapes workload metrics; Rollouts evaluates SLO
  analysis before advancing the canary. Backstage exposes read-only runtime
  status and has no cluster write access or Argo CD sync control.
- **Recovery:** A failed analysis aborts the canary while the stable Service
  remains selected. Restoring Git desired state requires human approval;
  Argo CD then reconciles the recovery revision.

See [architecture and trust boundaries](docs/ARCHITECTURE.md) for component
ownership and the detailed control flows.

## Results and limitations

The records below describe disposable local exercises on **2026-08-24**. The
developer-runtime and incident timings each come from one completed run;
they are individual observations, not averages across incidents or production
benchmarks. Earlier failed attempts remain in the linked records.

| Result | Recorded observation | Evidence and methodology |
| --- | --- | --- |
| Developer journey | **127.114s** from local request to Healthy service; **1** developer action and **9** inherited controls | [Runtime record](docs/evidence/DEVELOPER_SELF_SERVICE_RUNTIME.md#developer-experience-measurements) · [Timing harness](scripts/validate-progressive-delivery-runtime.sh) |
| Local publication | Repository in **0.021s**; first PR-ready branch in **0.099s** | [Measurements and simulation scope](docs/evidence/DEVELOPER_SELF_SERVICE_RUNTIME.md#developer-experience-measurements) · [Publisher](templates/secure-fastapi-service/publish.py) |
| Canary containment | Candidate stopped at **1/20 replicas (5%)**; stable Service stayed healthy; **1,606 / 32,120** synthetic requests failed | [Incident result](docs/evidence/INCIDENT_EXERCISE.md#measured-result) · [Measurement contract](services/secure-fastapi-service/docs/incident-exercise.md#measurement-contract) |
| Incident response | Detection **270.265s**, acknowledgment **8.543s**, restoration **374.620s**; human-approved Git recovery | [Timeline and definitions](docs/evidence/postmortems/INC-20260824T152814Z.md#timeline) · [Measurement contract](services/secure-fastapi-service/docs/incident-exercise.md#measurement-contract) |
| Supply-chain verification | Clean source (`source_dirty=false`), SPDX SBOM, Trivy policy pass, and offline detached Cosign verification | [Verification record and commands](docs/evidence/TRUSTED_ARTIFACT_PROVENANCE.md) · [Tracked artifact manifest](docs/evidence/manifests/ca4-trusted-artifact.json) |

**Measurement limits:** Publication uses local Git simulation, so the sub-second
timings exclude GitHub API and remote PR latency. Healthy-service timing starts
after cluster and namespace preparation and uses a previously built image.
Canary exposure measures replica counts; the exercise uses synthetic traffic
without a traffic router. Detection and restoration are timed from the first
synthetic 5xx; acknowledgment is timed from alert detection. The responder was
Codex with human authorization for recovery. External paging, production
on-call performance, and regional behavior were not measured.

## Evidence for reviewers

| Inspect | Direct links |
| --- | --- |
| Demo | [Written walkthrough](docs/DEMO.md) · [UI screenshots](docs/screenshots/README.md) |
| Implementation | [Backstage action](platform/backstage/packages/backend/src/actions/renderSecureFastapi.ts) · [Shared renderer](templates/secure-fastapi-service/render.py) · [Service source](templates/secure-fastapi-service/skeleton/app/main.py) · [Admission policies](policies/kyverno/platform-guardrails.yaml) |
| CI run | [Successful release-commit run #8](https://github.com/SecureCloudOps/ForgePath/actions/runs/32793913020) for `cea0cc8` · [Workflow definition](.github/workflows/validation.yml) |
| Test output | [Recorded SLO test output](docs/evidence/V2_VALIDATION.md#recorded-static-result) · [Historical v1 runtime output](docs/evidence/V1_VALIDATION.md) · [Test source](tests/) |
| Design decisions | [Architecture and ownership](docs/ARCHITECTURE.md#trust-boundaries-and-control-ownership) · [ADR index](docs/adr/README.md) (no ADRs recorded yet) |
| Threat model | [Trust boundaries and major threats](docs/THREAT_MODEL.md) |
| Operations | [Incident runbook](services/secure-fastapi-service/docs/incident-exercise.md) · [Progressive-delivery runbook](services/secure-fastapi-service/docs/progressive-delivery.md) · [Postmortem](docs/evidence/postmortems/INC-20260824T152814Z.md) |
| Release | [Published v2.0.0](https://github.com/SecureCloudOps/ForgePath/releases/tag/v2.0.0) · [Changelog](CHANGELOG.md) |

The CI link covers the released commit's static/security and Backstage checks;
the disposable runtime exercises have separate evidence records. The
[evidence index](docs/evidence/README.md) maps claims to source revisions,
measurements, and selected hashes. Raw runtime bundles under `.forgepath/` are
Git-ignored and are not available from this repository or the v2.0.0 release.
The linked records support review, but independent recomputation of those
historical measurements requires the raw bundles; the harnesses support new
local runs.

## Portal preview

![ForgePath service overview in Backstage](docs/screenshots/backstage-service-overview.png)

[Browse the UI proof](docs/screenshots/README.md) ·
[Open the portfolio overview](docs/portfolio/README.md)

## Run the local gates

Prerequisites: macOS or Linux, Git, Make, a Bash-compatible shell,
[mise](https://mise.jdx.dev/), and a running Docker engine.

Install the pinned toolchain and run the non-cluster release gates:

```sh
mise install
make validate-v1-static
```

Run a focused foundation check:

```sh
make validate-foundation
```

The static gate does not contact or mutate Kubernetes. It may build containers
and download locked packages or base images on first use. Vulnerability data is
an explicit online gate:

```sh
make validate-security
```

After explicit approval for the named disposable clusters, run the complete
local proof:

```sh
make validate-v1
```

Every runtime harness refuses a pre-existing target cluster, verifies the exact
Kind context before mutation, restores the original context, and deletes its
cluster on exit.

## Validation map

| Capability | Representative gate | What it demonstrates |
| --- | --- | --- |
| Foundation and service | `make validate-foundation` / `make validate-secure-fastapi` | Repository contract, renderer, service tests, chart render, schema and policy checks |
| Supply chain | `make validate-trusted-artifact` | OCI archive, clean-source metadata, Trivy report, SPDX SBOM, digest and local signature |
| GitOps and admission | `make validate-gitops-static` / `make validate-kyverno-runtime` | Restricted reconciliation, immutable promotion, compliant admission and negative fixtures |
| Platform boundaries | `make validate-platform-guardrails-static` | Ownership, approved registry, provenance, namespace, identity and exception controls |
| Observability | `make validate-observability-static` | Availability/latency SLOs, error budget, burn alerts, dashboard and restricted scrape path |
| Progressive delivery | `make validate-progressive-delivery-static` | 5/25/50/100 canary stages and fail-closed Prometheus analysis |
| Developer experience | `make validate-developer-self-service` | Golden-path publication, inherited controls and pre-generation rejection cases |
| Incident readiness | `make validate-incident-exercise-static` | Metric derivation, evidence integrity, human checkpoint and postmortem contract |

The [evidence index](docs/evidence/README.md) maps every material claim to its
permanent record and, where retained locally, its raw evidence bundle.

## Repository map

| Path | Responsibility |
| --- | --- |
| `platform/backstage/` | Authenticated developer entry point and read-only runtime integration |
| `templates/` | Secure service template and shared renderer |
| `services/` | Rendered reference service, Helm chart, catalog metadata and TechDocs |
| `policies/` | OPA/Conftest and Kyverno policy source plus negative fixtures |
| `gitops/` | Restricted Argo CD project, Application and local desired state |
| `scripts/` and `tests/` | Static gates, disposable runtime proofs and incident harness |
| `docs/evidence/` | Evidence index, validation records, corrective-action closure and postmortem |

## Scope and boundaries

ForgePath v2 deliberately proves one template, one service, one local GitOps
environment, one controlled defective release, and one human-approved recovery
path. It does not claim multi-cluster fleet management, production paging,
regional traffic behavior, or a hosted control plane. Those gaps are kept
visible in the [roadmap](docs/ROADMAP.md) and postmortem.

## Documentation

- [Architecture and trust boundaries](docs/ARCHITECTURE.md)
- [ForgePath v2 portfolio overview](docs/portfolio/README.md)
- [Evidence index](docs/evidence/README.md)
- [Operational incident exercise](docs/evidence/INCIDENT_EXERCISE.md)
- [Trusted-artifact provenance closure](docs/evidence/TRUSTED_ARTIFACT_PROVENANCE.md)
- [End-to-end demo](docs/DEMO.md)
- [Threat model](docs/THREAT_MODEL.md)
- [GitOps design and recovery](gitops/README.md)
- [Backstage boundary](platform/backstage/README.md)
- [Roadmap](docs/ROADMAP.md)
- [Architecture Decision Records](docs/adr/README.md)
- [v2 release notes](CHANGELOG.md)
- [Security policy](SECURITY.md)

## License

ForgePath is licensed under the [Apache License 2.0](LICENSE).

Copyright 2026 Mohamed SecureCloudOps. See [NOTICE](NOTICE).
