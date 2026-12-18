# Digivas Development

![Digivas terminal banner](./assets/banner.svg)

**AI systems integration, learning and orchestration — across Linux, Windows and Android.**

Building in the open as **Digivasconnect PTY (LTD)** — South Africa.
**Digivas Connect** is the practice — [the umbrella repo](https://github.com/digivasserver-ai/digivas-connect) says what that means; this is its public work log.

**[digivasserver-ai.github.io](https://digivasserver-ai.github.io/)** · [X](https://x.com/DigiDevTeam) · [digivas.server@gmail.com](mailto:digivas.server@gmail.com)

## What I do

**AI systems & integration.** MCP servers, agent memory with the guardrails written in code, multi-model and multi-tool wiring, local inference. The AI runs where I can watch it: versioned state, an audit trail, a kill switch, and a confidence gate before anything is allowed to act.

**AI learning & workshops.** Teaching AI systems in practice — building agents, writing the guardrails, and the evidence discipline that keeps a system honest when it is wrong. Workshops are in development; an outline will be published when it is ready.

**Condition design.** Designing the conditions an AI operates under: context architecture, instructions, constraints, evidence rules, gates and evaluation — so behaviour is predictable in a domain, not just impressive in a demo.

**Work orchestration.** Coordinating agents, services and people around a process: routing, supervision, heartbeats, checkpoints and recovery that assumes something will fail.

**Platforms:** Linux (openSUSE Tumbleweed is my daily driver), Windows, and Android — including software and hardware integration across them.

## How I work: the constraint

My daily machine happens to be a **Galaxy S24 FE (SM-S721B / r12s)** — Android 17, SDK 37, Exynos 2400, aarch64, kernel `6.1.162-android14-11`, verified boot green, locked bootloader, SELinux enforcing. Inside it runs **Termux**, and inside Termux a full **openSUSE Tumbleweed** userspace via **proot**, built by the Android SDK's own toolchain.

That is not the whole story, and it is not a novelty. It is a constraint I work inside on purpose, because a host that cannot be rebooted, upgraded, or re-provisioned has to be engineered differently: atomic writes instead of tmp files, retries in the parent shell, supervised services, state that survives a crash, and evidence that survives a claim. Every project below came out of that environment and has to run in it.

## Start here

- **[durable-sh](https://github.com/digivasserver-ai/durable-sh)** — shell primitives for
  environments that kill short-lived processes: inherited signal immunity, atomic writes,
  parent-shell retries, git lock recovery. MIT, 24/24 tests, [tagged releases](https://github.com/digivasserver-ai/durable-sh/releases).
- **[Signal 36: the Android profiler that kills your shell scripts](https://digivasserver-ai.github.io/signal-36.html)** —
  why `git`, `python3` and `rpm` randomly exit 164. Includes a PoC that captured the sender
  live — `traced_perf`, uid 9999, delivering via `sigqueue` — rather than inferring it.
- **[mcp-audit-toolkit](https://github.com/digivasserver-ai/mcp-audit-toolkit)** — audits MCP
  servers the way a client talks to them: credential-fingerprint leak scanning and stdio
  health probes.
- **[Self-maintaining AI memory layer](https://digivasserver-ai.github.io/ai-memory-layer.html)** —
  an agent that reads its own state, writes confidence-scored observations, forms reasoning
  chains, and commits itself to git. Guardrails (scope, rate, decency, audit, kill switch)
  built in, not retrofitted.

## Platform work: Android, Termux, proot

Android is one of the three platforms I work on, and where most of the systems and
reverse-engineering work lives. Recent, measured, and written up:

- **proot's boundary.** Android isolates userspace with a 39-bit TTBR0/TTBR1 split and
  `CONFIG_ARM64_SW_TTBR0_PAN`, so a userspace process has no mapping into kernel memory —
  verified from `/proc/config.gz` and a top-of-userspace `maps` read, not from a document.
- **The storage ledgers, separately.** Virtual reservation, zram (12 GiB, `lzo-rle`,
  measured 4.27×), and GPU memory are three different numbers. `dumpsys gpu`'s "Global
  total" moves across reads and counts processes with no GL context — it is driver
  accounting, not a VRAM capacity. This device has **no dedicated VRAM**; graphics memory is
  gralloc allocations out of system RAM.
- **Vendor settings, decoded.** An opaque packed settings blob becomes a verified feature
  table when you find the writer — `set(ordinal, value)` means the enum *is* the schema.
  A stored `1` and an enforced feature are different facts, and the vendor deletes the key
  rather than writing `0`.
- **The performance ceiling moves.** Samsung's CPU cap was measured at 1.44, 1.537 and
  1.632/1.728 GHz within hours, and later absent entirely. Any recorded cap figure on this
  device is a timestamped sample, never a fact — which is a better thing to tell someone
  than a number that expires.
- **A full IDE, not just a toolchain.** IntelliJ IDEA 2025.3's native `linuxARM64` build
  installs and runs in this proot with no root and no desktop environment, served over VNC
  on loopback (and to a browser via noVNC). The bundled JetBrains Runtime cannot initialise
  GTK here — six plausible causes were refuted before `-Djdk.gtk.verbose=true` showed the
  only variable was the JVM itself. Cost stated plainly: JCEF stays disabled on a system JDK.
  → [intellij-on-proot](https://github.com/digivasserver-ai/intellij-on-proot) ·
  [write-up](https://digivasserver-ai.github.io/intellij-on-proot.html)

Toolchain I build with, all native aarch64 from Termux: `aapt2`, `d8`, `javac` (JDK 17),
`apksigner`, `jadx`, `apktool`. Plus ADB, Shizuku, and the request-router verb layer that
sits in front of the device.

## Upstream open source

Honest record — I keep the failures stated:

| project | state |
|---|---|
| [**memanto #1911**](https://github.com/moorcheh-ai/memanto/pull/1911) | **merged** — Host-header hardening protecting browser-cookie memory and UI routes, with regression tests |
| [microG GmsCore #3750](https://github.com/microg/GmsCore/pull/3750) | **closed unmerged** — Kotlin-side session work and a reference server; mirror CI passed Debug + Release; the on-device Play Integrity verdict was never verified |
| [UpgradeAll #529](https://github.com/DUpdateSystem/UpgradeAll/pull/529) | **open** — an ARM64 Kotlin module compiled on an Android phone using Termux's native `aapt2`; a full APK/Rust build has not passed on this host |

**Active scope: contributing upstream to Termux, proot and the Android open-source projects
I depend on.** First patches are queued and unposted — I would rather send a re-measured
patch than a fast one. This profile says that plainly instead of claiming contributions
that have not landed.

Everything here is MIT/Apache-2.0 unless a repo says otherwise. I am looking for funding
and collaborators who want durable, testable open-source tooling — reach me by email.

## AI systems

- **Self-maintaining memory layer (v2)** — 10 observation types, causal/trend/context
  reasoning chains, a goals system, external input ingestion, and self-evaluation that
  writes a correction when a prediction fails.
- **[PROXY-JOURNAL](https://github.com/digivasserver-ai/PROXY-JOURNAL)** — a portable JS CLI
  for agent identity, memory, progress logs and context packs across LLM sessions.
- A private Android/Termux assistant lab with versioned state, audit logs and device
  integrations. An ongoing workspace, not a public product.
- **Braintrust MCP integration** ([braintrustdata](https://github.com/braintrustdata)) —
  wired Braintrust's hosted MCP server into my OpenCode coding agent: 60 tools (SQL over
  project logs, datasets, evals, prompts, Topics automations) callable from the terminal,
  plus the `bt` CLI and a first trace verified on the server. A platform integration, not
  an upstream patch.

## Kotlin & Android

- **[PureShell](https://github.com/digivasserver-ai/pureshell) — shell as a capability for Android** — a real PTY-backed shell running in-process inside a single app sandbox on the real kernel; not an emulator, not a container, not a VM. Embeddable Apache-2.0 SDK (conformance suite, differential testing, ARM CI), no root, no proot, no GPL. Built, installed, running on the lab device; Maven publication in preparation. [Animated display](https://digivasserver-ai.github.io/deepsync-pureshell.html).
- [microG remote DroidGuard experiment](https://github.com/microg/GmsCore/pull/3750) — see the
  table above; closed unmerged, verdict unverified.
- [UpgradeAll ARM64 build investigation](https://github.com/DUpdateSystem/UpgradeAll/pull/529) —
  compiling for Android on Android, without an x86 build host.
- [demo-emulator](https://github.com/digivasserver-ai/demo-emulator) — headless Android
  emulator workflow on GitHub Actions for microG demonstrations without KVM.

## Prototyping

Local simulators for exploring how payment and messaging flows behave — test harnesses
only, they never touch a live gateway or bypass any authorization:

- **Checkout-flow simulator** — reproduces a hosted checkout against a captured session to
  work out UI and error-path behaviour offline.
- **NFC / wallet terminal simulators** — model tap-to-pay and stored-balance flows so the
  interface and state machine can be exercised without hardware.
- **MCP read loop** — measures MCP tool-call caching (~100× amplification on a repeated
  read pattern).

## Writing

I write down what I could not verify, and I separate working prototypes from shipped
features. Every line in my docs is tagged `VERIFIED`, `RECORDED`, or `DEFECT` — including
the mistakes, which are usually the reusable part.

---

© 2026 Digivasconnect (Pty) Ltd — original work; each repository carries its own open-source license.
