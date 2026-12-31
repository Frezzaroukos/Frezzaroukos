# Aggelos Frantzeskakis

Self-taught developer from Rethymno, Crete, and founder of Anabasis. I build web products end to end and run them on Linux machines I look after myself.
**Open to a junior role in software, automation or infrastructure, in Crete or remote.**

*Αυτοδίδακτος developer από το Ρέθυμνο και founder του Anabasis. Φτιάχνω εφαρμογές από άκρη σε άκρη και τις τρέχω σε μηχανήματα Linux που φροντίζω ο ίδιος.*

[Portfolio](https://portfolio.axonos.dev) · [Ελληνικά](https://portfolio.axonos.dev/el/) · [CV (PDF)](https://portfolio.axonos.dev/assets/Aggelos-Frantzeskakis-CV.pdf) · [LinkedIn](https://www.linkedin.com/in/aggelos-frantzeskakis-7180b4361) · [contact@axonos.dev](mailto:contact@axonos.dev)

## Things you can open

| | What it is | Built with |
|---|---|---|
| **[Anabasis](https://anabasis.fit)** · live | My training log for anyone who trains: see what you did last time and how far you have come. Keeps working with no signal | React, TypeScript, Rust |
| **[MNEME](https://github.com/Frezzaroukos/mneme)** · alpha | Memory for AI agents that can answer "what did we know on that day?" | Python, SQLite, LanceDB, MCP |
| **[cloud-restore-drill](https://github.com/Frezzaroukos/cloud-restore-drill)** | Restores the latest backup from S3 every day, checks the data, and raises an alarm on failure or on silence. Not on a real AWS account yet | OpenTofu, Python, GitHub Actions, Kubernetes |
| **[local-llm-checks](https://github.com/Frezzaroukos/local-llm-checks)** | 47 graded questions, mostly in Greek, and 24 hidden instructions, for a language model you run yourself | Python |
| **[Oxw Nou](https://oxwnou.com)** · live | My family's shop for handmade candles, in Greek and English | React, Vite |
| **[Thermidor](https://thermidor.axonos.dev)** · live | A calorie diary that never leaves your browser | Next.js, React |
| **[Noticing failures](https://portfolio.axonos.dev/case-study/noticing-failures)** | One week of real incidents on my own machine: how each was noticed, what changed, and two false alarms | Linux, systemd, Python |

## Open source

Reports and measurements from my own AMD card. None of these is merged code.

- **llama.cpp [#34186](https://github.com/ggml-org/llama.cpp/issues/34186#issuecomment-7661267009):** wrong results on one GPU model, traced to one compiler version by testing compiler and target combinations. The maintainers' answer was to update the compiler.
- **llama.cpp [#34835](https://github.com/ggml-org/llama.cpp/discussions/34835):** a tutorial for running a 35B model on a 16 GB card, corrected after reader feedback.
- **Ollama [#19463](https://github.com/ollama/ollama/issues/19463#issuecomment-7736233840):** predicted against observed memory use for hybrid models.
- **NVIDIA garak [#2197](https://github.com/NVIDIA/garak/issues/2197#issuecomment-7736223121):** false positives in a model security check.

## How I work

I use AI coding agents every day. They write much of the code; tests, reproduction scripts and guards decide whether it ships, and I say plainly what has not been checked.

I also take on websites, booking pages and automations for local businesses: [services](https://portfolio.axonos.dev/#services).
