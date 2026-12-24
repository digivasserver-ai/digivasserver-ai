# Digivas Connect

![Digivas Connect — mission, rabbit-hole posture, and evidence discipline](./assets/banner.svg)

**AI systems integration, learning and orchestration — across Linux, Windows and Android.**

Building in the open as **Digivasconnect PTY (LTD)** · South Africa.
This is the public work log of the **Digivas Dev Project** — the engineering arm of [Digivas Connect](https://github.com/digivasserver-ai/digivas-connect) (the umbrella).

**[digivasserver-ai.github.io](https://digivasserver-ai.github.io/)** · [X](https://x.com/DigiDevTeam) · [digivas.server@gmail.com](mailto:digivas.server@gmail.com)

## What this is

A small AI systems practice. I build agents, memory, guardrails and the wiring that makes them reliable — then write the method down so it can be taught. The work spans Linux, Windows and Android, and it favours things that outlive the hype.

## In the rabbit hole

I position this work as a research program, not a product pitch. There is no finish line because the whole picture is never fully collected — every measurement is a partial record, and a good system keeps its partial memory honest. That is the posture behind everything here: measure, tag what is known, state what is not, and keep digging.

## The constraint (the method, not the headline)

My daily machine happens to be a **Galaxy S24 FE (SM-S721B / r12s)** — Android 17, SDK 37, Exynos 2400, aarch64, verified boot, locked bootloader, SELinux enforcing. Inside it: **Termux**, and inside Termux a full **openSUSE Tumbleweed** userspace via **proot**.

That is a hostile host on purpose. It cannot be treated like a disposable server, so the engineering has to be different: atomic state instead of temp files, parent-shell retries, supervised services, and evidence that survives a claim. The constraint produced the method; the method is the point.

## Start here

- **[durable-sh](https://github.com/digivasserver-ai/durable-sh)** — shell primitives for
  environments that kill short-lived processes: inherited signal immunity, atomic writes,
  parent-shell retries, git lock recovery. MIT, 24/24 tests.
- **[mcp-audit-toolkit](https://github.com/digivasserver-ai/mcp-audit-toolkit)** — audits MCP
  servers the way a client talks to them: credential-fingerprint leak scanning and stdio
  health probes. MIT.
- **[intellij-on-proot](https://github.com/digivasserver-ai/intellij-on-proot)** — a full
  desktop IDE running in an Android proot with no root and no desktop environment.
- **[PureShell](https://github.com/digivasserver-ai/pureshell)** — a real PTY-backed shell
  running in-process inside a single Android app, on the real kernel. No root, no proot, no
  GPL. Apache-2.0 embeddable SDK.
- **[PROXY-JOURNAL](https://github.com/digivasserver-ai/PROXY-JOURNAL)** — portable agent
  identity, memory and progress logs across LLM sessions, so a new session never starts from
  a blank slate.

## Writing (measured, limits included)

- [Signal 36 — the Android profiler that kills your shell scripts](https://digivasserver-ai.github.io/signal-36.html) — the sender captured live (`traced_perf`, uid 9999, `sigqueue`), not inferred.
- [The self-maintaining AI memory layer](https://digivasserver-ai.github.io/ai-memory-layer.html) — an agent that reads its own state, writes confidence-scored observations, and commits itself to git; guardrails in code.
- [IntelliJ IDEA on proot](https://digivasserver-ai.github.io/intellij-on-proot.html) — the JBR/GTK dead end, refuted causes first.

## How the work is built

- **AI systems & integration.** MCP servers, agent memory with guardrails in code, multi-model / multi-tool wiring, local inference. Versioned state, an audit trail, a kill switch, a confidence gate before anything acts.
- **AI learning & workshops.** Teaching AI systems in practice — building agents, writing the guardrails, and the evidence discipline that keeps a system honest when it is wrong. Workshops are in development; no session is claimed until one has run.
- **Condition design.** Designing the conditions an AI operates under: context, instructions, constraints, evidence rules, gates and evaluation — so behaviour is predictable in a domain, not just impressive in a demo.
- **Work orchestration.** Coordinating agents, services and people around a process: routing, supervision, heartbeats, checkpoints and recovery that assumes something will fail.

## Platforms & toolchain

Linux (openSUSE Tumbleweed, daily driver) · Windows · Android — software and hardware integration across them.

Native aarch64 from Termux: `aapt2`, `d8`, `javac` (JDK 17), `apksigner`, `jadx`, `apktool`, plus ADB, Shizuku, and a request-router verb layer in front of the device.

## Upstream (honest record)

| project | state |
|---|---|
| [moorcheh-ai/memanto #1911](https://github.com/moorcheh-ai/memanto/pull/1911) | **merged** — host-header hardening protecting browser-cookie memory and UI routes, with regression tests |
| [jackpal/gateway #53](https://github.com/jackpal/gateway/pull/53) | **open** — Linux: find the default route in Android policy tables (`RTA_TABLE 1055`) when it is not in `main`, where the netlink fallback currently drops it |
| [DUpdateSystem/UpgradeAll #529](https://github.com/DUpdateSystem/UpgradeAll/pull/529) | **open** — an ARM64 Kotlin module compiled on an Android phone using Termux's native `aapt2`; a full APK/Rust build has not passed on this host |
| [chrisjohntapp/suse-mcp #1](https://github.com/chrisjohntapp/suse-mcp/pull/1), [#2](https://github.com/chrisjohntapp/suse-mcp/pull/2), [#3](https://github.com/chrisjohntapp/suse-mcp/pull/3) | **open** — SUSE paths + real RPM macro sources; consolidated tools wired to their real signatures; command detection via `shutil.which` |
| [microG GmsCore #3750](https://github.com/microg/GmsCore/pull/3750) | **closed unmerged** — Kotlin-side session work and a reference server; mirror CI passed Debug + Release; the on-device Play Integrity verdict was never verified (also #3747, #3748 closed unmerged) |
| [DUpdateSystem/UpgradeAll #528](https://github.com/DUpdateSystem/UpgradeAll/pull/528) | **closed unmerged** — signal-36 guard for Gradle builds |

Also closed unmerged: memanto #1700, #1718, #1632; UpgradeAll-rules #213; OphirPay #609.

Queued, unposted patches are kept queued until they are re-measured against the current source. I would rather be slow and correct than fast and wrong.

## More

- [demo-emulator](https://github.com/digivasserver-ai/demo-emulator) — headless Android emulator workflow on GitHub Actions, without KVM.
- [screen-mic-live](https://github.com/digivasserver-ai/screen-mic-live) — Android screen + mic → live API, shell-privileged capture, no install, no root.
- [ci-repro](https://github.com/digivasserver-ai/ci-repro) — Gradle CI reference (build / artifact / release / dependency-submission / CodeQL).

## GitHub Pages map (2026-12-24)

- [wiki/GITHUB-PAGES-20261224.md](https://github.com/digivasserver-ai/dev-lab-memory/blob/master/wiki/GITHUB-PAGES-20261224.md) — the GitHub Pages map; file/URL lists and the "Current work" items are link steps with status dots (🟢 = HTTP 200, 🔴 = down).
- **PureShell `docs/*.md` are not deployed** (404 on the live site); the PureShell nav links the rendered `.html` pages instead (all 200).
- The atomic-write rule for tracked files now includes the durable step: fsync the tmp file, then after `os.replace` fsync the containing directory (a rename is not durable until the dir fsync).

Everything here is MIT/Apache-2.0 unless a repo says otherwise. Every claim in the notes is tagged `VERIFIED`, `RECORDED`, or `DEFECT` — including the mistakes, which are usually the reusable part.

---

© 2026 Digivasconnect (Pty) Ltd — original work; each repository carries its own open-source license.
