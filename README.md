# 🐾 Nio Tiny — Experimental `135M` Edge Coding Assistants & Micro-Models (`~250 MB` RAM)

[![License: BSL 1.1](https://img.shields.io/badge/License-BSL%201.1-blue.svg)](LICENSE)
[![Engine: nio-xs](https://img.shields.io/badge/Engine-nio--xs-orange.svg)](https://github.com/nio-labs/nio-xs)
[![Models: v0.7.0](https://img.shields.io/badge/Models-v0.7.0-emerald.svg)](https://github.com/nio-labs/nio-xs-models/releases/tag/v0.7.0)
[![RAM: ~250 MB](https://img.shields.io/badge/Active%20RAM-~250%20MB-purple.svg)](#quick-start)

## 💡 Why Nio Tiny?

> **How small can a self-verifying coding assistant get before it stops fitting in `250 MB` of RAM?**

Even `0.5B`–`1.5B` AI models need `~600 MB–1.8 GB` of RAM, which leaves out Raspberry Pi Zeros, `512 MB` IoT boards, and legacy hardware. **Nio Tiny** is our **experimental `135M` edge line** (`Orca XS` & `Tiny Meerkat`) testing how far **specialist routing, web grounding, `/teach` memory, and `--verify` self-repair** can stretch at `101 MB` per pod and `~250 MB` active RAM.

> **Honest expectations:** At `135M` parameters, Nio Tiny is best suited for **short scripts, simple helper functions, quick offline Q&A, and edge AI experiments** — not complex multi-file software engineering. For heavy daily coding, use [**Nio Orca**](https://github.com/nio-labs/nio-orca) (`85–92%` HumanEval) or [**Nio Meerkat**](https://github.com/nio-labs/nio-mink).
- **`Orca XS` (`13 × 135M`):** `13` capability micro-pods aligned with `Orca S` (`lead`, `pod-0`..`pod-5`, + `6` Reasoners) loaded **1 at a time** so active RAM stays `~250 MB`, with `3.4×` HumanEval recovery under 16-round `--verify`.
- **`Mink S` (`0.5B IQ3_XXS`, formerly `Tiny Meerkat`):** **`319 MB`** `IQ3_XXS` `0.5B` Reflex model (`67.68%` HumanEval, `70.0%` MBPP, `624.1 MB` RSS) with `0.5B` Wave 1 LoRAs, `/teach` memory, and `--verify`.
- **`Mink XS` (`2 × 135M`):** **`202 MB`** edge companion (`~334 MB` RSS) tuned for fast chat, Q&A, and lightweight scripts.

---

## 🧩 Tiny Models Included (`v0.6.6`)

| Model | Command | Topology | Disk Size | Active RAM |
| :--- | :--- | :--- | :---: | :---: |
| **Orca XXS (`15L`)** | `nioxs orca-xxs` | **`6 × ~81.6M Q4_K_M`** (`lead`, `reasoner`, `explain-docs`, `writing-edit`, `ops-cli`, `general`; sequential 1 at a time) | **`~386 MiB`** | **`70.7–78.9 MB`** |
| **Orca XS** | `nioxs orca-xs` | **`13 × 135M`** (aligned with `Orca S`: `lead`, `pod-0`..`pod-5`, `reasoner`, `architect`, `algo/repair/test/security-reasoner`; 1 active at a time) | `~1.3 GB` | **`~200–300 MB`** |
| **Mink S** | `nioxs mink-s` | **`0.5B IQ3_XXS`** (`Reflex` + `0.5B` Wave 1 LoRAs + `/teach` memory + `--verify`) | **`319 MB`** | **`624.1 MB`** |
| **Mink XS** | `nioxs mink-xs` | **`2 × 135M`** (edge chat, Q&A, `/teach` memory, light scripts) | **`202 MB`** | **`~334 MB`** |

---

## 📊 Ranked Benchmark Leaderboard (HumanEval `164` & MBPP `100`)

| Rank | Model / Fleet | Active Params | Pods & Total Size | HumanEval (`164`) | MBPP (`100`) | Host RAM (`VmHWM`) | CPU Speed |
| :---: | :--- | :---: | :--- | :--- | :--- | :--- | :--- |
| **1** | Stock `Qwen2.5-Coder-3B` (`FP16`) | `3.0B` | `1` pod | `81.10%` (`133/164`) | `74.0%` (`74/100`) | — | — |
| **2** | Stock `Qwen2.5-Coder-3B` (`INT4`) | `3.0B` | `1` pod | `79.27%` (`130/164`) | `73.0%` (`73/100`) | — | — |
| **3** | **`Orca S`** (`135M` Lead + `0.5B` Pods, 16-round) | **`135M / 0.5B`** | `135M + 13×0.5B` (`~5.0 GB`) | **`72.56%`** (`119/164`) | **`74.0%`** (`74/100`) | **`~582 MB`** | **`~20 w/s`** |
| **4** | **`Mink S`** (`0.5B IQ3_XXS`, 16-round) | **`0.5B`** | **`1` pod (`319 MB`)** | **`67.68%`** (`111/164`) | **`70.0%`** (`70/100`) | **`624.1 MB`** | **`~15–25 w/s`** |
| **5** | `SmolLM2-1.7B-Instruct` (`FP16`, Pass@1)* | `1.7B` | `1` pod | `~37.2%` | — | `~3.4 GB` | — |
| **6** | `SmolLM2-360M-Instruct` (`FP16`, Pass@1)* | `360M` | `1` pod | `~16.5%` | — | `~750 MB` | — |
| **7** | **`Orca XS`** (`13× 135M`, 16-round) | **`135M`** | **`13 pods / 1.76B`** (`~1.3 GB`, `101 MB/pod`) | **`14.63%`** (`24/164`)* | **`26.0%`** (`26/100`)* | **`~333 MB`** | **`~40+ w/s`** |
| **8** | **`Mink XS`** (`2× 135M`, 16-round) | **`135M`** | **`2 pods`** (`202 MB`) | **`10.37%`** (`17/164`) | **`26.0%`** (`26/100`) | **`~334 MB`** | **`~40+ w/s`** |
| **9** | `SmolLM2-135M-Instruct` (`FP16`, Pass@1)* | `135M` | `1` pod | `~7.9%` | — | `~300 MB` | — |

*\*Orca XS, Mink XS & Mink S evaluated on Modal L4 (16-round `--verify`). `Qwen2.5-Coder-3B` (`FP16`/`INT4`) ran in the same multi-round harness; `SmolLM2` single-shot Pass@1 baselines are from HuggingFaceTB.*

---

## ⚡ Quick Start

### 1. Install `nioxs`
```bash
curl -fsSL https://raw.githubusercontent.com/nio-labs/nio-xs/main/install.sh | bash
```

### 2. Pull Tiny Models (`v0.6.4`)
```bash
# 2-model self-healing herd (~202 MB total)
nioxs pull mink-s

# 13-pod capability fleet aligned with Orca S (~1.3 GB total, ~250 MB active RAM)
nioxs pull orca-xs
```

### 3. Run Locally
```bash
# Tiny Meerkat (2× 135M)
nioxs mink-s "write a python function to check palindrome"
nioxs mink-s --retries 16 "write a python function to merge two sorted lists"

# Orca XS (23× 135M: Web Scout -> Lead -> Specialist Pod -> Guard -> Reasoning-Think)
nioxs orca-xs "write a python function to add two numbers"
nioxs orca-xs --relay --retries 8 "write me js lang do-while loop"
```

---

## 🔬 Orca XXS (`15L Q4_K_M` — `< 80 MB` Peak RSS Edge Fleet)

**Orca XXS (`15L Q4_K_M`)** is built for ultra-small devices (`< 100 MB` Peak RSS, `~386 MiB` total disk) by pruning `SmolLM2-135M-Instruct` by 50% (`15` evenly spaced layers, `~81.6M` params, `63.78 MiB` per pod), dropping heavy coding/SQL, and running **1 pod at a time sequentially** in native Zig [`nioxxs`](https://github.com/nio-labs/nio-xs/blob/main/crates/xxs-zig/src/main.zig) (`70.7–78.9 MB` Peak RSS, `~1.0–2.5s` per pod call).

### 6-Pod Capability Fleet
| Role | Pod ID | Responsibility |
| :--- | :--- | :--- |
| **Router (1)** | `lead` | Fast intent classification (`< 1s`) across the 5 specialist pods, or direct reply for greetings/trivial prompts |
| **Reasoner (1)** | `reasoner` | 3–5 bullet plans, pros/cons, troubleshooting checklists, and small-decision breakdowns |
| **Action (4)** | `explain-docs` | Plain-English technical/concept explanations & crisp bullet summaries |
| | `writing-edit` | Grammar fixes, email/message drafting, rewriting & tone cleanup |
| | `ops-cli` | Quick shell, Git, Linux, Docker & operational commands/checklists |
| | `general` | Everyday concise Q&A, definitions & simple daily assistant tasks |

### What Orca XXS (`15L Q4_K_M`) Can Do vs. Cannot Do

| Category | ✅ Can Do (Recommended Use Cases) | ❌ Cannot Do (Use `Mink S` / `Orca Nano`+ Instead) |
| :--- | :--- | :--- |
| **Small Decisions & Planning** | Manage small decisions with pros/cons lists, 3–5 bullet action plans, and troubleshooting checklists (`reasoner`) | Deep strategic planning, long multi-constraint optimization, or multi-step chain-of-thought math |
| **Simple Questions & Q&A** | Answer simple everyday questions, quick definitions, and basic factual lookups (`general`) | Up-to-date web facts, niche/obscure trivia, or guaranteed hallucination-free encyclopedic recall |
| **Explanations & Summaries** | Explain technical concepts in plain English and summarize short paragraphs into crisp bullets (`explain-docs`) | Long-document synthesis (multi-page PDFs/logs) — edge context is short (`max_length=320`) |
| **Writing & Editing** | Fix grammar/typos, clean up tone, rewrite short sentences, and draft concise emails/messages (`writing-edit`) | Long-form essays, creative fiction, or multi-page technical specifications |
| **CLI & Ops Commands** | Provide quick, standard Linux/Git/Docker one-liners and short operational checklists (`ops-cli`) | Complex bash/Ansible/Terraform orchestration or debugging multi-service production outages |
| **Coding & SQL** | *(Intentionally dropped in 15L)* — only trivial 1–2 line shell snippets via `ops-cli` | Python/Rust/TS/Go synthesis, HumanEval/MBPP coding tasks, multi-file refactors, or complex SQL queries |
| **Memory & Execution** | Sequential 1-pod-at-a-time execution in `nioxxs` (`< 80 MB` Peak RSS, `~386 MiB` total disk) | Simultaneous multi-pod loading (pushes RSS to `~130–155 MB`) |

#### Sample Prompts

**✅ Can Do (Good Fit for `nioxxs orca-xxs`)**
- `nioxxs orca-xxs "Should I use SQLite or PostgreSQL for a small single-node local app? Give pros and cons."` → routes to `reasoner` → `general` (small decision + pros/cons)
- `nioxxs orca-xxs "What is a reverse proxy in simple terms?"` → routes to `explain-docs` (plain-English concept explanation)
- `nioxxs orca-xxs "Fix grammar and make this polite: 'hey send me the report asap i need it today'"` → routes to `writing-edit` (tone & grammar cleanup)
- `nioxxs orca-xxs "How do I find all .log files larger than 50MB in /var/log?"` → routes to `ops-cli` (quick Linux command)

**❌ Cannot Do (Use `Mink S` / `Orca Nano`+ Instead)**
- `"Write a lock-free ring buffer in Rust with unit tests"` → requires multi-file/systems code synthesis (`Orca Nano`+)
- `"Write a SQL query with 4 joins and a window function to rank monthly cohort retention"` → complex SQL is dropped in `15L` (`Orca Nano`+)
- `"Read this 20-page PDF log dump and find every memory leak across services"` → exceeds short edge context (`max_length=320`)
- `"What happened in today's stock market?"` → 100% offline with no live web access

#### Real-World Use Cases
- **Raspberry Pi Zero & `256–512 MB` IoT Boards:** Run an offline CLI helper for Linux/Git/Docker commands (`ops-cli`) and troubleshooting checklists (`reasoner`) without hitting OOM.
- **Air-Gapped / Travel Laptops:** Get instant everyday Q&A (`general`) and plain-English technical explanations (`explain-docs`) with zero internet and minimal CPU/battery draw.
- **Tiny Containers & Sidecars:** Embed a `< 80 MB` Peak RSS assistant (`~386 MiB` total disk) for small decision pros/cons (`reasoner`), grammar/tone cleanup (`writing-edit`), and drafting short status updates.
- **Legacy Low-RAM Machines:** Run fast `~1.0–2.5s` CPU inference on older hardware that cannot load `0.5B`–`1.5B` models.

---

## 📜 License

- **Nio Tiny (`nio-tiny`) & Model Weights (`nio-xs-models`):** Licensed under [**Business Source License 1.1 (`BSL 1.1`)**](LICENSE).
- **Runtime (`nio-xs`):** Licensed under the **MIT License**.
