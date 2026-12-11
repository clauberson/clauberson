# Open-source project roadmap

**Status:** MCP Guardian, Architecture Lens and Release Sentinel are experimental, pre-release projects (Python 3.11+, no third-party runtime dependencies). Expanded scopes below and the future backlog are proposals, not commitments or claims of implemented capabilities.

## Available today

- [MCP Guardian](https://github.com/clauberson/mcp-guardian): local inventory of MCP server aliases from explicit JSON without executing or connecting to servers.
- [Architecture Lens](https://github.com/clauberson/architecture-lens): deterministic Java package/import inventory using a limited line-based heuristic.
- [Release Sentinel](https://github.com/clauberson/release-sentinel): local artifact SHA-256 verification against a supplied trusted digest.

## Proposed next priorities

| Order | Project | Goal | Initial deliverable |
| --- | --- | --- | --- |
| 1 | MCP Guardian | Local visibility into agent-tool permissions | Read-only configuration inventory and capability-change report |
| 2 | Architecture Lens | Understand architecture changes in Java repositories | Dependency graph and pull-request architecture diff |
| 3 | Release Sentinel | Evidence-based release verification | CLI combining SBOM, signature and provenance checks |

## 1. MCP Guardian

**Problem:** Developers install multiple tool servers and agent skills, but configuration changes and permissions are difficult to review consistently.

**Proposed expanded scope:** local CLI (Python 3.11+), adapters for two documented MCP client configuration formats, redacted inventory, baseline/diff of server declarations and capabilities, machine-readable JSON and human-readable report. Default to read-only; no connection to untrusted servers without explicit approval. Do not collect or export credentials. Use synthetic fixtures.

**Acceptance criteria:** deterministic reports; secrets redacted; documented detection limitations; exit codes and schema versioning; tests for malformed configs and config changes; reproducible local demo.

**Non-goals:** replacing an agent runtime, claiming to detect every malicious tool, automatically modifying configs or blocking traffic.

## 2. Architecture Lens

**Problem:** Code review sees individual changed files but often misses dependency and boundary changes across modules.

**Proposed expanded scope:** Java/Maven analysis, package-level dependency graph, cyclic-dependency detection, configurable boundary rules, base/head diff and Mermaid/JSON export. Use a parser and build metadata; treat runtime wiring as an explicit limitation. Integrate as a GitHub Action after the local CLI works.

**Acceptance criteria:** fixture repository with known cycles and allowed/forbidden edges; deterministic output; tests for renamed files and dependency changes; documented false-positive limitations; sample pull request showing an architectural diff.

**Non-goals:** automatic architecture redesign, exhaustive runtime call graphs, or LLM-generated facts without evidence.

## 3. Release Sentinel

**Problem:** Release checks are scattered across SBOM, vulnerability, signature and provenance tools.

**Proposed expanded scope:** policy-driven CLI orchestrating established scanners/verifiers rather than reimplementing them; read SPDX or CycloneDX SBOM; compare package inventories; validate artifact checksums; verify signatures/provenance using documented tools and configured trust roots; produce JSON and a concise Markdown summary.

**Acceptance criteria:** synthetic valid/invalid bundles, explicit pass/fail/unknown states, fail-closed policy when required evidence is absent, no release mutation by default, reproducible example workflow and documented trust model.

**Non-goals:** promising that a passed release is vulnerability-free, embedding signing secrets or replacing established vulnerability databases.

## Additional planned initiative

- [Hardened Linux Kernel](https://github.com/clauberson/linux-kernel) — independent hardening initiative based on upstream Linux; see the [public planning roadmap](https://github.com/clauberson/linux-kernel/issues/44). No validated hardened release or security improvement is claimed here.

## Future backlog (proposals)

- **Linux Health Center:** read-only local diagnosis of system health and hardening.
- **Local AI Observatory:** reproducible local model performance benchmarks.
- **Legacy Modernizer:** evidence-driven inventory of legacy application modernization risks.
- **Chaos Lab:** controlled local resilience exercises for distributed services.

## Launch checklist

Before publishing a versioned release or launching a future project: validate a real use case, survey comparable tools, choose and document an appropriate license, prepare a runnable demo, add tests and CI, document security boundaries and contribution process, and publish an honest first release. Use small increments; avoid announcing unimplemented features as available.
