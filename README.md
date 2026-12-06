# Hi — Independent AI Systems Operator, Technical QA & Linux Infrastructure Builder

📍 Grand Forks, ND (US Central Time) · Open to **100% Remote** technical roles (AI Evaluation/QA, Linux & GPU Infrastructure Ops, QA Automation, Internal AI Operations)

I architect, verify, and operate complex Linux, multi-GPU inference, and applied AI systems using structured AI-assisted engineering workflows—focusing on **security isolation, fail-closed QA verification, empirical benchmarking, and root-cause debugging**.

---

### Pinned Showcase Repositories

1. **[`secure-vm-stack`](https://github.com/stephengk950-beep/secure-vm-stack)** — Encrypted multi-hop Linux KVM/libvirt isolation stack featuring headerless `dm-crypt` (AES-256-XTS + Argon2id) vaults, chained **Mullvad → IVPN → Tor** gateways with fail-closed `nftables` kill switches, live online vault/disk resizing, and an automated offline + live leak-verification test suite (98+ live checks).
2. **[`dpssim`](https://github.com/stephengk950-beep/dpssim)** — Offline **Python + Rust hybrid** Monte Carlo combat simulator (25,000 rolls) and multi-basin gear optimizer with automated Python/Rust numerical parity tests, binary game-data cross-checking, and optional SSH worker offload with graceful local fallback.
3. **[`ai-systems-benchmarks`](https://github.com/stephengk950-beep/ai-systems-benchmarks)** — Verified engineering benchmarks & QA case studies:
   - **Visual Geolocation Reranker (`geo3`):** Leakage-free photographer/drive-disjoint evaluation cutting Im2GPS3k median error to **88 km** (12 km urban) and YFCC4k to **278 km**, deployed in an egress-firewalled non-root Docker container.
   - **Dual-RTX PRO 6000 Blackwell Inference Ops:** Multi-GPU vLLM/SGLang benchmarking (up to 1,249 tok/s aggregate), PLE CPU-offload vs. GPU-resident A/B (3.6× single-stream speedup), and `systemd` BMC thermal control.
   - **Fail-Closed Vision-LLM Web QA Harness:** Multi-viewport Shadow DOM capture (0.00%–0.037% pixel diff) and concurrent vision batching cutting wall time by **49.8%**.

---

### Core Toolkit
- **Linux & Virtualization:** Ubuntu, KVM/libvirt, `dm-crypt`/LUKS, `nftables`, WireGuard, Tailscale, `systemd`, Docker / Docker Compose, SSH automation
- **QA, Evaluation & Verification:** `pytest`, numerical parity testing, leakage-free benchmark design, live network/leak verification, Chrome CDP / Playwright capture, fail-closed telemetry
- **AI & GPU Operations:** vLLM, SGLang, OpenAI-compatible gateways & multi-host failover, MCP tooling, SQLite/FTS5 + semantic reranking, multi-agent workflow orchestration
- **Languages & Data (AI-Assisted Architecture & Verification):** Python, Rust, Bash, SQLite, TOML/JSON schemas

*Additional private production repositories (real-time telemetry/QA release pipelines, multi-tenant self-hosted knowledge platforms, and private gateway tooling) and live architecture walkthroughs are available upon request.*
