# ryupneica
Template Software factory with SLSA 

This PoC is more decorative than functional, it does not require much of tinkering to get the ryupneica working.

More information about SLSA : https://slsa.dev/ and about Dependency Track : https://dependencytrack.org/

list of tools


| Tool Name              | Purpose of Tool                          |
|------------------------|-------------------------------------------|
| Kubernetes             | Container orchestration platform          |
| Tekton Pipelines       | CI/CD pipeline execution in Kubernetes    |
| Tekton Chains          | Supply‑chain signing and provenance       |
| Kaniko                 | Container image building inside Kubernetes|
| Trivy                  | SBOM generation and vulnerability scanning|
| Dependency‑Track       | SBOM ingestion and vulnerability analysis |
| CoreDNS                | DNS resolution inside the Kubernetes cluster |
| Container Registry     | Stores built container images             |


                   ┌───────────────────────────┐
                   │   1. Source Intake        │
                   │   (Repo → Verification)   │
                   └─────────────┬─────────────┘
                                 │
                                 ▼
                   ┌───────────────────────────┐
                   │   2. Build Environment    │
                   │   Provisioning (Ephemeral)│
                   └─────────────┬─────────────┘
                                 │
                                 ▼
                   ┌───────────────────────────┐
                   │   3. Trusted Build        │
                   │   (Tekton / Kaniko / CI)  │
                   └─────────────┬─────────────┘
                                 │
                                 ▼
                   ┌───────────────────────────┐
                   │   4. SBOM Generation      │
                   │   (Trivy / Syft)          │
                   └─────────────┬─────────────┘
                                 │
                                 ▼
                   ┌───────────────────────────┐
                   │   5. Provenance Signing   │
                   │   (Tekton Chains / Cosign)│
                   └─────────────┬─────────────┘
                                 │
                                 ▼
                   ┌────────────────────────────┐
                   │   6. Artifact Storage      │
                   │   (Registry + Attestations)│
                   └─────────────┬──────────────┘
                                 │
                                 ▼
                   ┌───────────────────────────┐
                   │   7. SBOM Upload          │
                   │   (Dependency‑Track)      │
                   └─────────────┬─────────────┘
                                 │
                                 ▼
                   ┌────────────────────────────┐
                   │   8. Policy Evaluation     │
                   │   (Vuln Gates / Compliance)│
                   |           TODO             |
                   └────────────────────────────┘
