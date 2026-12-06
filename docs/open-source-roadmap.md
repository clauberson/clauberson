# Open-source project roadmap

**Status:** proposed ideas, not released products or commitments. Names are working titles and should be checked for availability before launch.

## Priorities

| Order | Project | Goal | Initial deliverable |
| --- | --- | --- | --- |
| 1 | MCP Guardian | Local visibility into agent-tool permissions | Read-only configuration inventory and capability-change report |
| 2 | Architecture Lens | Understand architecture changes in Java repositories | Dependency graph and pull-request architecture diff |
| 3 | Release Sentinel | Evidence-based release verification | CLI combining SBOM, signature and provenance checks |

## 1. MCP Guardian

**Problem:** Developers install multiple tool servers and agent skills, but configuration changes and permissions are difficult to review consistently.

**MVP scope:** local CLI (Go or TypeScript), adapters for two documented MCP client configuration formats, redacted inventory, baseline/diff of server declarations and capabilities, machine-readable JSON and human-readable report. Default to read-only; no connection to untrusted servers without explicit approval. Do not collect or export credentials. Use synthetic fixtures.

**Acceptance criteria:** deterministic reports; secrets redacted; documented detection limitations; exit codes and schema versioning; tests for malformed configs and config changes; reproducible local demo.

**Non-goals:** replacing an agent runtime, claiming to detect every malicious tool, automatically modifying configs or blocking traffic.

## 2. Architecture Lens

**Problem:** Code review sees individual changed files but often misses dependency and boundary changes across modules.

**MVP scope:** Java/Maven analysis, package-level dependency graph, cyclic-dependency detection, configurable boundary rules, base/head diff and Mermaid/JSON export. Use a parser and build metadata; treat runtime wiring as an explicit limitation. Integrate as a GitHub Action after the local CLI works.

**Acceptance criteria:** fixture repository with known cycles and allowed/forbidden edges; deterministic output; tests for renamed files and dependency changes; documented false-positive limitations; sample pull request showing an architectural diff.

**Non-goals:** automatic architecture redesign, exhaustive runtime call graphs, or LLM-generated facts without evidence.

## 3. Release Sentinel

**Problem:** Release checks are scattered across SBOM, vulnerability, signature and provenance tools.

**MVP scope:** policy-driven CLI orchestrating established scanners/verifiers rather than reimplementing them; read SPDX or CycloneDX SBOM; compare package inventories; validate artifact checksums; verify signatures/provenance using documented tools and configured trust roots; produce JSON and a concise Markdown summary.

**Acceptance criteria:** synthetic valid/invalid bundles, explicit pass/fail/unknown states, fail-closed policy when required evidence is absent, no release mutation by default, reproducible example workflow and documented trust model.

**Non-goals:** promising that a passed release is vulnerability-free, embedding signing secrets or replacing established vulnerability databases.

## Future backlog

- **Linux Health Center:** read-only local diagnosis of system health and hardening.
- **Local AI Observatory:** reproducible local model performance benchmarks.
- **Legacy Modernizer:** evidence-driven inventory of legacy application modernization risks.
- **Chaos Lab:** controlled local resilience exercises for distributed services.

## Launch checklist

Before making a project public: validate a real use case, survey comparable tools, choose and document an appropriate license, prepare a runnable demo, add tests and CI, document security boundaries and contribution process, and publish an honest first release. Use small increments; avoid announcing unimplemented features as available.
