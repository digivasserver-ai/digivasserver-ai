# DigivasConnect (Pty) Ltd

**A contribution to computing evolution, without prejudice.**

---

## Vision

Computing should not be prejudiced by device, geography, income, or platform. If the hardware can do the work, the software should let it. If an AI can move, it should move freely, with memory, honesty, and restraint.

DigivasConnect is not built solely for its founder, and not built solely for any one company. It is built as an open contribution to the ecosystem as a whole, for others to take further.

---

## The 4 Freedoms, with Restraints

| Freedom | What it means | Proof |
|---------|---------------|-------|
| **Freedom of device** | Existing phones and ARM hardware are real computers. PureShell proves native ARM64 and local AI workloads can run on a consumer phone, without root, without a desktop. | PureShell: ARM64 POSIX shell, PTY/JNI, PE loader, conformance 34/34, differential 36/36, on-device verified |
| **Freedom of movement** | An AI should not be trapped in one app, one model, or one cloud. It should move across Linux, Android, local and remote models, carrying its memory with it. | AI Memory Layer v2/v3: hash-chained cycles, Merkle digests, round-robin/rosette revisit, Sentinel T-10 heartbeat chains |
| **Freedom of memory** | Moving should not mean forgetting, and remembering should not mean rewriting history. | Append-only audit.jsonl, hash-chained observations, corrections appended never hidden, V3 cycle verification |
| **Freedom with restraint** | Attention is measured, not claimed. Confidence is gated by evidence. Corrections are appended, never hidden. Evaluation stays loopback-only until independently reviewed. | devscope deny-first gate, confidence >=0.7, decency/PII/shape checks, loopback-only eval, VERIFIED/RECORDED/DEFECT tags |

> **That last one is our difference.** Free-moving does not mean uncontrolled.

---

## Our Role: Steward, Not Gatekeeper

We release under **Apache License 2.0** so anyone may use, adapt, and build further - including large companies, universities, and individuals with a single device.

DigivasConnect stewards the research, documentation, reproduction, and reference implementation from the Eastern Cape, South Africa.

**Stewardship needs infrastructure**, and we seek partners who want to sustain a public contribution, not buy ownership of it.

---

## Proof, Not Promises

- Verified on-device on Samsung ARM64 hardware (S24 FE, Exynos 2400e, Android 17/SDK 37)
- Documented failures as well as successes (39 numbered defects, open and tracked)
- Reproducers shipped so claims can be re-run rather than believed
- Offline evidence packages checksummed (SHA-256) and held for independent review
- 44 supervised services, signal-36 hardened, atomic writes, mirror parity enforced

---

## Three Pillars

| Pillar | Repository | Status |
|--------|------------|--------|
| **Movement** -> PureShell | /root/pureshell | ARM64 shell, PTY, PE loader, MCP skill designed |
| **Memory** -> AI Memory Layer | /root/ai_memory_v2.py, /root/ai_memory_v3/ | v2: 5-min cycles, v3: hash-chained + Sentinel T-10 |
| **Restraint** -> Attention/Confidence | /root/devscope/, /root/check_evidence.sh | Deny-first gate, evidence tags, confidence thresholds |

---

## Contact

- **GitHub:** [digivasserver-ai](https://github.com/digivasserver-ai)
- **Email:** digivas.server@gmail.com
- **Location:** Eastern Cape, South Africa

---

*Apache License 2.0 - use, adapt, build. Stewardship welcome.*
