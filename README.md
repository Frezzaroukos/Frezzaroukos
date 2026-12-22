# Aggelos Frantzeskakis

Software, automation and AI, from Rethymno, Crete.
*Λογισμικό, αυτοματισμοί και AI, από το Ρέθυμνο.*

I'm self-taught. I build small, careful tools for people and small businesses: apps that work offline, automations that ask before they act, and sites that say plainly what they can and cannot do.
*Είμαι αυτοδίδακτος. Φτιάχνω μικρά, προσεκτικά εργαλεία για ανθρώπους και μικρές επιχειρήσεις: εφαρμογές που δουλεύουν offline, αυτοματισμούς που ρωτούν πριν δράσουν, και sites που λένε καθαρά τι μπορούν και τι δεν μπορούν.*

**How I work:** I tell you what I can't promise before we start, I write the plan down before I build, and I'd rather say no than ship something I can't stand behind.
*Πώς δουλεύω: λέω τι δεν μπορώ να υποσχεθώ πριν ξεκινήσουμε, γράφω το σχέδιο πριν χτίσω, και προτιμώ να πω όχι παρά να παραδώσω κάτι που δεν υπερασπίζομαι.*

**[portfolio.axonos.dev](https://portfolio.axonos.dev)** · [Ελληνικά](https://portfolio.axonos.dev/el/) · [Services](https://portfolio.axonos.dev/#services)

## What I've built

- **ErrorBet**: AI-powered football odds anomaly detector. Trained on tens of thousands of historical matches across major European leagues. Live dashboard, bilingual. *(private code)*
- **[Anabasis](https://github.com/Frezzaroukos/anabasis)**: an offline-first tracker for weighted calisthenics and skill progressions. React and TypeScript PWA, optional Rust/Axum + SQLite sync, Tauri desktop. Open source (MIT), 1143 automated tests · [live app](https://anabasis.axonos.dev)
- **[AXON OS](https://github.com/Frezzaroukos/axon-os)** *(archived)*: a local-first Linux action layer. It shows a preview and asks for explicit approval before any desktop automation, then verifies and records the result.
- **Oxw Nou**: the storefront for my family's handmade candles. Catalogue, scent guide, order requests without prepayment, Greek and English · [oxwnou.com](https://oxwnou.com) *(private code)*
- **Thermidor**: a privacy-first calorie diary PWA. Everything stays in the browser · [thermidor.axonos.dev](https://thermidor.axonos.dev) *(private code)*

## What I'm working on now

- **Local inference on AMD.** Running Qwen4-35B-A3B (Q8_0, 34.6 GB) on an RX 7600 XT 16 GB with llama.cpp: 141 tok/s prompt, 19 tok/s generation (HIP, experts offloaded to CPU). *Μέτρηση σε δική μου κάρτα.*
- **AXONOS**: a personal system for my own machine and projects, built to notice its own failures. The case study is on the [portfolio](https://portfolio.axonos.dev/case-study/noticing-failures).
- **MNEME**: an alive memory system for multi-agent AI. Bitemporal SQLite facts, bge-m3 vector embeddings (LanceDB), decay-ranked semantic search, and an MCP API that every agent on the machine shares. 43 facts, 11 tools, automated health monitoring.
- **ErrorBet**: a live odds anomaly detector for football. ML models, proprietary rating system, automated value detection.
- Looking for a role in software or AI development, in Crete or remote.

## Open Source

Contributing to [llama.cpp](https://github.com/ggml-org/llama.cpp) (~139k stars), [ollama](https://github.com/ollama/ollama) (~190k stars), [garak](https://github.com/NVIDIA/garak) (~10k stars), and [L1B3RT4S](https://github.com/elder-plinius/L1B3RT4S) (~24k stars). Documentation, bug reproductions, and security analysis on my own AMD hardware.

**llama.cpp:**
- Docs PR [#34522](https://github.com/ggml-org/llama.cpp/pull/34522): HIP/ROCm backend guide *(open)*.
- [Tutorial](https://github.com/ggml-org/llama.cpp/discussions/34835): running a 35B MoE model on a 16GB AMD GPU with `-cmoe`, real benchmarks.
- Reproduced [#34186](https://github.com/ggml-org/llama.cpp/issues/34186#issuecomment-7661267009) and [#34167](https://github.com/ggml-org/llama.cpp/issues/34167#issuecomment-7661267295) on gfx1102 with measurements.

**Other projects:**
- ollama [#19463](https://github.com/ollama/ollama/issues/19463#issuecomment-7736233840): VRAM KV cache over-prediction proof for MoE models (3.76-6.26x).
- garak [#2197](https://github.com/NVIDIA/garak/issues/2197#issuecomment-7736223121): MitigationBypass false-positive analysis, patch endorsement.
- L1B3RT4S [#31](https://github.com/elder-plinius/L1B3RT4S/issues/31#issuecomment-7736241486): Claude 4+ jailbreak effectiveness analysis.

## What I can build for you

Custom apps · websites and booking pages · bots and automations · logo and brand identity · menus and materials for venues and events · honest advice on running a small business. Every project starts with a short conversation and a written proposal: [details on the portfolio](https://portfolio.axonos.dev/#services).

## Tools

TypeScript, React, Next.js, Python, Rust (working level), SQL, DuckDB, Vitest, pytest · llama.cpp, Ollama, ROCm · Linux (Niri/Wayland), Tauri, Docker.
