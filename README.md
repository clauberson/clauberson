<p align="center">
  <img src="assets/profile-banner.svg" alt="Clauberson — Software engineering, architecture, systems, security and AI" width="100%"/>
</p>

<p align="center">
  <strong>English</strong> · <a href="README.pt-BR.md">Português (Brasil)</a> · <a href="https://clauberson.github.io/">Personal website</a> · <a href="https://www.linkedin.com/in/clauberson-pinheiro-714713142/">LinkedIn</a>
</p>

## About

I'm a software engineer from Brazil interested in building reliable systems, exploring software architecture, and turning technical experiments into useful open-source projects.

My work spans backend engineering, software architecture, security tooling, native Linux applications and interactive scientific visualization. I value clear design, reproducible results, and software that people can understand, use and improve.

## Architecture & backend engineering

<table>
  <tr>
    <td width="50%" valign="top">
      <a href="https://github.com/clauberson/spring-boot-native"><strong>Spring Boot Native</strong></a><br/>
      <sub>BACKEND &amp; RUNTIME ENGINEERING</sub><br/><br/>
      A GraalVM native-image adaptation of the RealWorld Java application, demonstrating authentication, API integration and native compilation. Based on the upstream RealWorld implementation credited in the repository.<br/><br/>
      <code>Java 17</code> <code>Spring Boot 3</code> <code>GraalVM</code><br/><br/>
      <a href="https://github.com/clauberson/spring-boot-native">Source &amp; documentation →</a>
    </td>
  </tr>
</table>

## Security & developer tooling

All three projects are **experimental, pre-release**, require Python 3.11+ and have no third-party runtime dependencies.

- [MCP Guardian](https://github.com/clauberson/mcp-guardian) — Inventories server aliases from explicitly supplied MCP JSON configuration without exposing environment values, command arguments or URLs, or connecting to servers.
- [Architecture Lens](https://github.com/clauberson/architecture-lens) — Produces a deterministic package/import inventory from selected Java sources using a limited line-based heuristic.
- [Release Sentinel](https://github.com/clauberson/release-sentinel) — Verifies the SHA-256 of a selected local artifact against a caller-supplied trusted digest and reports match or mismatch.

## Systems, performance & open-source exploration

**[Transmission](https://github.com/clauberson/transmission)** — Experimental work in a development fork: optional performance instrumentation, reproducible benchmark harnesses, network profiles, statistical KPI comparisons, performance dashboards and CI regression guardrails. The original BitTorrent client is maintained by the upstream Transmission project. No benchmark results are claimed here.

**[ARTEX](https://github.com/clauberson/ARTEX)** — Community fork of a self-hosted AI-assisted security testing platform, intended for authorized environments. The upstream project combines multi-agent workflows, scope controls, and evidence-backed findings. See the repository for its original authorship and license.

**[Hardened Linux Kernel](https://github.com/clauberson/linux-kernel)** — Planned hardening initiative in a fork of [upstream Linux](https://github.com/torvalds/linux). The [public roadmap](https://github.com/clauberson/linux-kernel/issues/44) targets attack-surface reduction, memory protection, integrity and reproducible security validation. This is planning-stage work; no hardened release or validated security improvements are claimed.

## Creative engineering

<table>
  <tr>
    <td width="50%" valign="top">
      <a href="https://github.com/clauberson/sistema-solar"><strong>Solar System V3</strong></a><br/>
      <sub>SCIENTIFIC VISUALIZATION</sub><br/><br/>
      <a href="https://github.com/clauberson/sistema-solar"><img src="https://raw.githubusercontent.com/clauberson/sistema-solar/HEAD/docs/media/demonstracao.jpg" alt="Solar System V3 demonstration preview" width="100%"/></a><br/><br/>
      Explore an interactive 3D solar system with time controls, scientific scales, local orbital models and optional JPL Horizons synchronization.<br/><br/>
      <code>JavaScript</code> <code>Three.js</code> <code>WebGL</code> <code>Playwright</code><br/><br/>
      <a href="https://github.com/clauberson/sistema-solar">Source &amp; demo →</a>
    </td>
    <td width="50%" valign="top">
      <a href="https://github.com/clauberson/farol-de-nevoa"><strong>Farol de Névoa</strong></a><br/>
      <sub>NATIVE GAME ENGINEERING</sub><br/><br/>
      <a href="https://github.com/clauberson/farol-de-nevoa"><img src="https://raw.githubusercontent.com/clauberson/farol-de-nevoa/HEAD/docs/capturas.png" alt="Farol de Névoa gameplay screenshots" width="100%"/></a><br/><br/>
      A native Linux 3D platformer with six stages, fixed-step physics, controller support, persistent progress and procedurally generated art and audio.<br/><br/>
      <code>C++17</code> <code>OpenGL</code> <code>GLFW</code> <code>Linux</code><br/><br/>
      <a href="https://github.com/clauberson/farol-de-nevoa">Source &amp; build instructions →</a>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <a href="https://github.com/clauberson/tate"><strong>TATE — Adrift Station</strong></a><br/>
      <sub>LOW-LEVEL SYSTEMS PROGRAMMING</sub><br/><br/>
      A native Linux platformer prototype written in C, with three stages, a custom rendering pipeline and headless gameplay verification.<br/><br/>
      <code>C17</code> <code>X11</code> <code>Make</code> <code>Linux</code><br/><br/>
      <a href="https://github.com/clauberson/tate">Source &amp; build instructions →</a>
    </td>
    <td width="50%" valign="top">
      <a href="https://github.com/clauberson/veloz12"><strong>VELOZ / 12</strong></a><br/>
      <sub>NATIVE GAME ENGINEERING</sub><br/><br/>
      <a href="https://github.com/clauberson/veloz12"><img src="https://raw.githubusercontent.com/clauberson/veloz12/HEAD/previews/fase-1.png" alt="VELOZ / 12 first-stage gameplay preview" width="100%"/></a><br/><br/>
      An original pseudo-3D racing and survival game with six stages, eleven AI rivals, procedural graphics and replayable stages.<br/><br/>
      <code>C++17</code> <code>SDL2</code> <code>CMake</code><br/><br/>
      <a href="https://github.com/clauberson/veloz12">Source &amp; build instructions →</a>
    </td>
  </tr>
</table>

## Engineering focus

| Area | Interests and technologies |
| :--- | :--- |
| **Software architecture & backend** | Java · Spring · APIs · distributed systems |
| **Systems engineering** | Linux · C/C++ · automation · runtime performance |
| **Security & AI engineering** | Secure software delivery · AI agents · local models · tool governance |
| **Creative engineering** | Scientific visualization · WebGL · native games |

## What's next

[Open-source project roadmap](docs/open-source-roadmap.md) — MCP Guardian, Architecture Lens and Release Sentinel are experimental pre-release projects. Their expanded capabilities and the future backlog remain proposals.

## Collaboration

I welcome technical feedback, issues and contributions. If a project is useful to you, explore its documentation, share your experience or open an issue with a reproducible example.

<p align="center">
  <a href="https://clauberson.github.io/"><strong>Personal website</strong></a> · <a href="https://github.com/clauberson?tab=repositories">All repositories</a> · <a href="https://www.linkedin.com/in/clauberson-pinheiro-714713142/">LinkedIn</a>
</p>
