# Digivas Connect

![Digivas Connect banner](./assets/banner.svg)

> **Mission:** To research and develop intelligent mobile computing systems that combine artificial intelligence, native execution, and autonomous task management, transforming smartphones into powerful, accessible computing environments.

Building in the open as **Digivasconnect PTY (LTD)** · South Africa.\
This is the public engineering log of the **Digivas Dev Project** — the research and open-source arm of Digivas Connect.

[Website](https://digivasserver-ai.github.io/) · [X](https://x.com/DigiDevTeam) · [Limitations](./LIMITATIONS.md) · [Email](mailto:digivas.server@gmail.com)

> [!NOTE]
> Every claim in these repositories is tagged `VERIFIED`, `RECORDED`, or `DEFECT` — including failed hypotheses and hardware limits.

---

## Core Focus

1. **Artificial Intelligence & Agent Memory** — versioned state, confidence-scored observations, guardrails in code, MCP security auditing, and autonomous orchestration.
2. **Native Mobile Execution** — PTY-backed in-process shells (`PureShell`), ARM64 Kotlin/Gradle builds on-device via Termux `aapt2`, and signal-hardened shell primitives (`durable-sh`).
3. **Autonomous Task Management** — supervised services, heartbeat verification, retry-in-parent recovery, atomic writes, and mirror-parity enforcement.

---

## Flagship Work

| Project | Role | License | Evidence |
| --- | --- | --- | --- |
| **[PureShell](https://github.com/digivasserver-ai/pureshell)** | PTY-backed shell running in-process on Android — no root, no proot, no GPL. | Apache-2.0 | `52/52` conformance · `36/36` differential vs dash |
| **[durable-sh](https://github.com/digivasserver-ai/durable-sh)** | Bash primitives for hostile hosts (signal immunity, atomic writes, parent retries, git lock recovery). | MIT | `24/24` tests · tagged releases |
| **[mcp-audit-toolkit](https://github.com/digivasserver-ai/mcp-audit-toolkit)** | Credential-fingerprint leak scanning and stdio health probes for MCP servers. | MIT | README · methodology · sample audit |
| **[device-control-mcp](https://github.com/digivasserver-ai/device-control-mcp)** | JSON-RPC 2.0 MCP server wrapping Android UI via ADB (observe-safe by default, no root). | — | public repo (Dec 2026) |
| **[request-router](https://github.com/digivasserver-ai/request-router)** | Typed verb-gated routing layer sitting in front of device/lab actions. | — | public repo (Dec 2026) |
| **[digivas-connect](https://github.com/digivasserver-ai/digivas-connect)** | AI systems integration, learning, and orchestration across Linux, Windows, and Android. | GPL-3.0 | public repo (Dec 2026) |

---

## The Host Constraint

Daily development runs on a **Samsung Galaxy S24 FE (SM-S721B / r12s)** — Android 17 / SDK 37, Exynos 2400e, aarch64, verified boot, locked bootloader, SELinux enforcing — running **Termux** + **openSUSE Tumbleweed (proot)**. Treating a phone as a real engineering host forces durable design: atomic writes, parent-shell retries, supervised daemons, and explicit limits (see [LIMITATIONS.md](./LIMITATIONS.md)).

---

## Research Notes & Live Pages

- [Signal 36](https://digivasserver-ai.github.io/signal-36.html) — Android `traced_perf` / `BIONIC_SIGNAL_PROFILER` notes and capture method.
- [IntelliJ on proot](https://digivasserver-ai.github.io/intellij-on-proot.html) — desktop IDE inside Android proot without root or DE.
- [AI memory layer](https://digivasserver-ai.github.io/ai-memory-layer.html) — self-maintaining memory with guardrails in code (`48` unique defect IDs).
- [PureShell animated display](https://digivasserver-ai.github.io/deepsync-pureshell.html) · [ARM64 notes](https://digivasserver-ai.github.io/arm64.html) · [Lab time](https://digivasserver-ai.github.io/lab-time.html)

---

## Upstream Contributions (honest record)

| Project | State |
| --- | --- |
| [moorcheh-ai/memanto #1911](https://github.com/moorcheh-ai/memanto/pull/1911) | **merged** — host-header hardening + regression tests |
| [jackpal/gateway #53](https://github.com/jackpal/gateway/pull/53) | **open** — Android policy-table default route when not in `main` |
| [DUpdateSystem/UpgradeAll #529](https://github.com/DUpdateSystem/UpgradeAll/pull/529) | **open** — ARM64 Kotlin module built on-device via Termux `aapt2` |
| [chrisjohntapp/suse-mcp #1 · #2 · #3](https://github.com/chrisjohntapp/suse-mcp/pulls) | **open** — SUSE paths, real RPM macros, tool wiring |
| [microG GmsCore #3750](https://github.com/microg/GmsCore/pull/3750) | **closed unmerged** — on-device Play Integrity verdict never verified |

---

## Additional Repos

- [demo-emulator](https://github.com/digivasserver-ai/demo-emulator) — headless Android emulator workflow on GitHub Actions (no KVM).
- [screen-mic-live](https://github.com/digivasserver-ai/screen-mic-live) — shell-privileged screen + mic capture pipeline (no root).
- [ci-repro](https://github.com/digivasserver-ai/ci-repro) — Gradle CI reference (build, artifact, release, dependency submission, CodeQL).
- [PROXY-JOURNAL](https://github.com/digivasserver-ai/PROXY-JOURNAL) — portable agent identity, memory, and progress logs across sessions.

---

## Support & Collaboration

We welcome collaborators, technical reviewers, and sponsors who value reproducible, testable open-source mobile systems.\
Contact: [digivas.server@gmail.com](mailto:digivas.server@gmail.com) *(GitHub Sponsors application pending — `FUNDING.yml` links activate once approved).*

---

© 2026 Digivasconnect (Pty) Ltd — each repository carries its own open-source license.
