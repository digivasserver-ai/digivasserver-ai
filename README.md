# Digivas Connect

![Digivas Connect banner](./assets/banner.svg)

**AI systems integration, learning and orchestration — across Linux, Windows and Android.**

Building in the open as **Digivasconnect PTY (LTD)** · South Africa.  
This is the public work log of the **Digivas Dev Project** — the engineering arm of [Digivas Connect](https://github.com/digivasserver-ai/digivas-connect) (the umbrella).

[digivasserver-ai.github.io](https://digivasserver-ai.github.io/) · [X](https://x.com/DigiDevTeam) · [digivas.server@gmail.com](mailto:digivas.server@gmail.com)

---

## What this is

A small AI systems practice. I build agents, memory, guardrails and the wiring that makes them reliable — then write the method down so it can be taught. The work spans Linux, Windows and Android, and it favours things that outlive the hype.

I position this work as a **research program**, not a product pitch. There is no finish line because the whole picture is never fully collected — every measurement is a partial record, and a good system keeps its partial memory honest. That is the posture behind everything here: **measure · tag what is known · state what is not · keep digging.**

---

## The constraint (the method, not the headline)

My daily machine is a **Galaxy S24 FE (SM-S721B / r12s)** — Android 17, SDK 37, Exynos 2400, aarch64, verified boot, locked bootloader, SELinux enforcing. Inside it runs **Termux**, and inside Termux a full **openSUSE Tumbleweed** userspace via **proot**.

That is a hostile host on purpose. It cannot be treated like a disposable server, so the engineering is different: atomic state instead of temp files, parent-shell retries, supervised services, and evidence that survives a claim. The constraint produced the method; the method is the point.

---

## Start here — measured, limits included

| Project | What it is | License | Evidence |
|---|---|---|---|
| **[durable-sh](https://github.com/digivasserver-ai/durable-sh)** | Shell primitives for environments that kill short-lived processes — inherited signal immunity, atomic writes, parent-shell retries, git lock recovery. | MIT | 24/24 tests, tagged releases |
| **[Signal 36](https://digivasserver-ai.github.io/signal-36.html)** | Android's `traced_perf` / `BIONIC_SIGNAL_PROFILER` kills shell scripts with exit 164. Live sender captured (`traced_perf`, uid 9999, `sigqueue`). | — | PoC + live capture |
| **[mcp-audit-toolkit](https://github.com/digivasserver-ai/mcp-audit-toolkit)** | Audits MCP servers the way a client talks to them — credential-fingerprint leak scanning + stdio health probes. | MIT | README, METHODOLOGY, SAMPLE-AUDIT |
| **[PureShell](https://github.com/digivasserver-ai/pureshell)** | PTY-backed shell running in-process inside a single Android app on the real kernel — embeddable Apache-2.0 SDK, no root, no proot, no GPL. | Apache-2.0 | 34/34 conformance, 29/29 differential, 14/14 on-device |
| **[IntelliJ on proot](https://digivasserver-ai.github.io/intellij-on-proot.html)** | Full desktop IDE running in an Android proot with no root and no desktop environment. | — | JBR/GTK dead ends refuted |
| **[Self-maintaining AI memory layer](https://digivasserver-ai.github.io/ai-memory-layer.html)** | Agent that reads its own state, writes confidence-scored observations, commits itself to git. Guardrails built in. | — | 48 unique defect ids, guardrails in code |

---

## How the work is built

**AI systems & integration.** MCP servers, agent memory with guardrails in code, multi-model / multi-tool wiring, local inference. Versioned state, audit trail, kill switch, confidence gate before anything acts.

**AI learning & workshops.** Teaching AI systems in practice — building agents, writing guardrails, evidence discipline that keeps a system honest when wrong. Workshops in development.

**Condition design.** Designing the conditions an AI operates under: context, instructions, constraints, evidence rules, gates, evaluation — predictable behaviour in a domain, not just impressive in a demo.

**Work orchestration.** Coordinating agents, services and people: routing, supervision, heartbeats, checkpoints, recovery that assumes something will fail.

**Native aarch64 toolchain from Termux:** `aapt2`, `d8`, `javac` (JDK 17), `apksigner`, `jadx`, `apktool`, ADB, Shizuku, plus a request-router verb layer in front of the device.

---

## Upstream (honest record)

| project | state |
|---|---|
| [moorcheh-ai/memanto #1911](https://github.com/moorcheh-ai/memanto/pull/1911) | **merged** — host-header hardening protecting browser-cookie memory + UI routes, with regression tests |
| [jackpal/gateway #53](https://github.com/jackpal/gateway/pull/53) | **open** — Android policy-table default route when not in `main` |
| [DUpdateSystem/UpgradeAll #529](https://github.com/DUpdateSystem/UpgradeAll/pull/529) | **open** — ARM64 Kotlin module compiled on an Android phone via Termux's native `aapt2` |
| [chrisjohntapp/suse-mcp #1 · #2 · #3](https://github.com/chrisjohntapp/suse-mcp/pulls) | **open** — SUSE paths + real RPM macro sources, tools wired to real signatures |
| [microG GmsCore #3750](https://github.com/microg/GmsCore/pull/3750) | **closed unmerged** — on-device Play Integrity verdict never verified |

Queued, unposted patches stay queued until re-measured against current source. I would rather be slow and correct than fast and wrong.

---

## GitHub Pages map

[wiki/GITHUB-PAGES-20261224.md](https://github.com/digivasserver-ai/dev-lab-memory/blob/master/wiki/GITHUB-PAGES-20261224.md) — the GitHub Pages map; file/URL lists and "Current work" items are link steps with status dots (🟢 = HTTP 200, 🔴 = down).

---

## More

- [demo-emulator](https://github.com/digivasserver-ai/demo-emulator) — headless Android emulator workflow on GitHub Actions, without KVM.
- [screen-mic-live](https://github.com/digivasserver-ai/screen-mic-live) — Android screen + mic → live API, shell-privileged capture, no install, no root.
- [ci-repro](https://github.com/digivasserver-ai/ci-repro) — Gradle CI reference (build / artifact / release / dependency-submission / CodeQL).
- [PROXY-JOURNAL](https://github.com/digivasserver-ai/PROXY-JOURNAL) — portable agent identity, memory and progress logs across LLM sessions.

---

## Looking for

Funding and collaborators who want durable, testable open-source tooling.  
Reach me by [email](mailto:digivas.server@gmail.com).

---

© 2026 Digivasconnect (Pty) Ltd — original work; each repository carries its own open-source license.  
Every claim in the notes is tagged `VERIFIED`, `RECORDED`, or `DEFECT` — including the mistakes, which are usually the reusable part.
