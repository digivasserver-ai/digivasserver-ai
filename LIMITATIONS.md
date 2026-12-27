# Limitations — what this lab does not claim

**Last updated:** 2026-12-27  
**Host:** Samsung Galaxy S24 FE (SM-S721B / r12s), Android 17 / SDK 37, Exynos 2400e, aarch64 openSUSE Tumbleweed in Termux proot, no root, no VM.

This is a standing record of what the Digivas Dev Project **does not do, does not have, and does not claim**. It exists so that no stale page, demo, or README ever overstates what is real.

---

## 1. No foundation model training on-device

- There is **no GPU compute path** on this host: no `libvulkan*`, no `libOpenCL*`, no PyTorch, no transformers, no PEFT.
- QLoRA fine-tuning is **external** (an external GPU machine → GGUF → ollama import here). Step 2 (external training) has not run.
- Local inference runs on CPU-only Ollama (`qwen3:0.6b`, `qwen2.5-coder-3b`) or the remote NVIDIA API (`nvidia/nemotron-3-ultra-550b-a55b`). Leba, the retrieval index, uses **zero GPU**.
- ollama is **flapping** — the port goes HTTP 200 → HTTP 000 unpredictably. The baseline confusion test scored 0/8 with every answer empty because the service died mid-run. That result is **invalid**, not evidence.

## 2. No root access

- `su` is unreachable at six checked paths. `/data/adb/*` is denied.
- Three root-manager APKs are installed but **inert** — presence ≠ active root.
- `verifiedbootstate=green`, `flash.locked=1`, `vbmeta=locked`, `warranty_bit=0`, Knox intact, SELinux Enforcing.
- dm-verity is `G/enforcing`. A tampered system partition cannot boot.

## 3. Proot fakes system state

- `id -u` reports 0; the real UID is 10386 (`u0_a10386`, Termux app uid), readable from `/proc/self/status`.
- `uname -r` reports `6.17.0-PRoot-Distro`; the real kernel is `6.1.162-android14-11`.
- `/proc/uptime|loadavg|stat|version|cpuinfo` are frozen static files. `/proc/net/tcp` is Permission denied.
- Every `/system/bin` exec returns rc=126 inside the proot. The proot reaches the device only via ADB.
- Any claim about device state must be verified over ADB, never from inside the proot.

## 4. No completed sale, no wallet balance

- The operator wallet (Kazang/Lesaka VAS) stands at **R0.00**. End-to-end vending and redeem-direction measurements are **blocked**, not done.
- The end-to-end fulfilment flow has a documented blocker at each step. Nothing is vend-sold until the balance actually rises.
- Payment is **owner-gated** — `kazang buy`/`loadfunds` never runs without explicit owner authorization.

## 5. No Termux/proot contributions landed

- `org:termux author:digivasserver-ai type:pr` → **0 results**.
- `repo:termux/proot-distro` → **0 PRs** from this account.
- `repo:termux/proot` → **0 PRs** from this account.
- Upstream patches are **queued and unposted** until re-measured against current source. The proot-distro CPU-cap draft was refuted by live reads (`scaling_max == cpuinfo_max` on every cluster) and not posted.

## 6. No GPU-accelerated anything

- The GPU is functional for display/composition: Vulkan 1.3.0, 183 clean loads / 0 failures, platform device `22200000.sgpu`, clock 252 MHz of 900 MHz max.
- But **no dedicated VRAM** — GPU buffers come from `gpu_buffer_dma_heap` + gralloc out of system RAM (107.4 MiB measured).
- The other 21 devfreq accelerator nodes (NPU, DSP, ISP, camera, codec) return EACCES for UID 2000 — state is **inconclusive**, not off.
- Leba, PureShell, device-control MCP, and all lab software run without GPU compute.

## 7. No device-side secrets or customer data in public repos

- Credentials live in `/root/.profile` and `/root/.secrets/` only — never in git.
- `check_evidence.sh` blocks screenshots, dumpsys, APKs, keystores, temp leftovers, IMEI-shaped strings, and ANDROID_ID assignments from commits.
- `secret_gate.py` does value-based scanning against live secret stores before any commit or tarball.
- No customer PII, no provider endpoints, no session identifiers are published.

## 8. The host is saturated

- Load average ~22 on 10 cores (2.2× oversubscribed). `proot` itself is the dominant consumer (~81%, ~59 points kernel time — syscall translation over ptrace).
- MemFree ~1.4% (101 MB); 4.44 GiB swapped into zram (disksize 12 GiB, mem_limit=0).
- Thermal Status 3 = SEVERE (measured live, fluctuates).
- CPU clock caps **oscillate minute-to-minute** (measured by device_metrics.py). Any single cap reading is a timestamped sample, not a constant.

## 9. GitHub mirror is behind

- The GitHub memory mirror token is **invalid** (401). Local is 223 commits ahead of GitHub; GitLab is at parity.
- A fine-grained PAT with `contents:write` on `digivasserver-ai/dev-lab-memory` is needed to restore the push.

## 10. What IS verified

This is not an empty list. The lab's real, VERIFIED work includes:

- 613 VERIFIED-tagged lines in the playbook, 50 numbered defects each with a reproduction command.
- PureShell: 34/34 conformance, 29/29 differential vs dash, 14/14 on-device (r12s), CI green.
- 44 supervised long-lived services, 44/44 up, heartbeat + pid liveness model.
- AI memory layer v2/v3 with guardrails in code (scope/rate/confidence/decency/PII/shape checks, kill switch, append-only audit).
- Leba retrieval index: 102,676 chunks, 133,378 secrets redacted at ingest, guarded rebuild that refuses to bless a collapsed index.
- Device-control MCP: JSON-RPC over Unix socket + HTTP + stdio, observe-vs-act gated, audit log, verified end-to-end against the device.
- Continuous metrics collector: CPU cap oscillation proven, thermal tracked, load recorded.
- `trap '' 36` on every script — measured 0/300 signal-36 deaths under guard vs 13/100, 10/100, 3/100 unguarded.
- Upstream PR record: memanto #1911 merged, microG #3750 closed unmerged (stated honestly), UpgradeAll #529 open, suse-mcp #1–#3 open.

---

**How to use this document:** If you are considering collaborating, funding, or hiring from this lab, start here. Every claim outside this document should be traceable to a reproduction command in the lab's wiki. When in doubt, ask for the command.