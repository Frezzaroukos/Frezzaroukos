# Aggelos Frantzeskakis

**19, self-taught, from Rethymno, Crete.** I build things that work offline, ask before they act, and say what they can't do.

*Αυτοδίδακτος, από το Ρέθυμνο. Φτιάχνω εργαλεία που δουλεύουν χωρίς internet, ρωτούν πριν δράσουν, και λένε καθαρά τι δεν μπορούν.*

```
                    ┌─────────────────────────────────────┐
                    │  I'd rather say no than ship        │
                    │  something I can't stand behind.    │
                    └─────────────────────────────────────┘
```

**[portfolio.axonos.dev](https://portfolio.axonos.dev)** · [Ελληνικά](https://portfolio.axonos.dev/el/) · [Services](https://portfolio.axonos.dev/#services) · [contact@axonos.dev](mailto:contact@axonos.dev) · [LinkedIn](https://www.linkedin.com/in/aggelos-frantzeskakis-7180b4361)

---

### What I've built

| Project | What it does | Links |
|---------|-------------|-------|
| **Anabasis** | Offline-first tracker for weighted calisthenics. React/TS PWA, Rust/Axum sync, Tauri desktop. 1143 tests. | [source](https://github.com/Frezzaroukos/anabasis) · [live](https://anabasis.axonos.dev) |
| **MNEME** | Alive memory for multi-agent AI. Bitemporal SQLite facts, time-travel queries (`as_of`, `known_at`), bge-m3 vectors, decay-ranked search, MCP API. 128 facts, 32 tests + 438 fuzz scenarios. | [source](https://github.com/Frezzaroukos/mneme) |
| **ErrorBet** | AI-powered football odds anomaly detector. ML models on tens of thousands of historical matches. Live dashboard, bilingual. | *(private)* |
| **Oxw Nou** | Storefront for handmade candles. Catalogue, scent guide, order requests, GR+EN. | [oxwnou.com](https://oxwnou.com) |
| **Thermidor** | Privacy-first calorie diary. Everything stays in the browser. | [live](https://thermidor.axonos.dev) |
| **AXONOS** | Personal system for my machine, built to notice its own failures. | [case study](https://portfolio.axonos.dev/case-study/noticing-failures) |

### What I'm working on

- **Local inference on AMD.** Running Qwen4-35B-A3B (Q8_0, 59.4 GB) on an RX 7600 XT 16 GB via llama.cpp: 141 tok/s prompt, 19 tok/s generation. HIP backend, experts offloaded to CPU.
- **MNEME time-travel.** Just shipped bitemporal queries — the system can answer "what did we know then?" vs "what do we know now about then?" Passes 6/6 on a temporal versioning test where naive timestamps score 4/6.
- Looking for a role in software or AI development, in Crete or remote.

---

### Open Source

Contributing to [llama.cpp](https://github.com/ggml-org/llama.cpp), [ollama](https://github.com/ollama/ollama), [garak](https://github.com/NVIDIA/garak), and [L1B3RT4S](https://github.com/elder-plinius/L1B3RT4S). Bug reproductions, measurements, and security analysis on my own AMD hardware.

**llama.cpp**
- [Tutorial](https://github.com/ggml-org/llama.cpp/discussions/34835): running a 35B MoE on a 16 GB AMD GPU with `-cmoe`, real benchmarks
- Reproduced HIP flash attention codegen bug on gfx1102 ([#34186](https://github.com/ggml-org/llama.cpp/issues/34186#issuecomment-7661267009)) — isolated it to clang 22 for one specific GPU arch, workaround confirmed on 4543/4543 tokens
- Reproduced ROCm regression [#34167](https://github.com/ggml-org/llama.cpp/issues/34167#issuecomment-7661267295) — fixed in ROCm 7.2.1

**Other projects**
- ollama [#19463](https://github.com/ollama/ollama/issues/19463#issuecomment-7736233840): proved VRAM KV cache over-prediction for MoE (3.76–6.26x)
- garak [#2197](https://github.com/NVIDIA/garak/issues/2197#issuecomment-7736223121): MitigationBypass false-positive analysis
- L1B3RT4S [#31](https://github.com/elder-plinius/L1B3RT4S/issues/31#issuecomment-7736241486): jailbreak effectiveness analysis

---

### What I can build for you

Custom apps · websites and booking pages · bots and automations · logo and brand identity · menus and materials for venues. Every project starts with a short conversation and a written proposal → [details](https://portfolio.axonos.dev/#services)

### Tools

`TypeScript` · `React` · `Next.js` · `Python` · `Rust` · `SQL` · `DuckDB` · `Vitest` · `pytest` · `llama.cpp` · `Ollama` · `ROCm/HIP` · `Linux` · `Niri/Wayland` · `Tauri` · `Docker`
