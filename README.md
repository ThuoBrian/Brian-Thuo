# Brian Gachau Thuo

**Senior Rust Engineer · Systems & Backend · Nairobi, Kenya**

I write Rust for software that has to keep working on machines I'll never see: cross-platform CLIs, desktop apps and backend services.

**Portfolio:** [thuobrian.github.io/Brian-Thuo](https://thuobrian.github.io/Brian-Thuo/)

---

## Selected work

- **[lime-ad-blocker](https://github.com/ThuoBrian/lime-ad-blocker)**: cross-platform hosts-file ad blocker. Privilege-separated, atomic writes with backups, refuses suspicious blocklists, CI on macOS, Windows and Linux.
- **[Model Downloader](https://github.com/ThuoBrian/model-downloader)**: desktop app for multi-GB model files. Resumable `Range` downloads, SHA-256 verification, `cfg`-gated Win32/macOS code, a single 8 MB binary.
- **[Laptop Inventory API](https://github.com/ThuoBrian/Laptop_Inventory_CLI)**: Actix-web, SQLx and PostgreSQL. Race-safe guarded updates, transactional deletes, HTMX dashboard.
- **[PR Context Builder](https://github.com/ThuoBrian/pr-context-builder)**: Rust CLI using `git2` that builds PR review briefings, with a pluggable LLM backend trait.

Also built: [disk-scavenger](https://github.com/ThuoBrian/disk-scavenger) (Rust), [AI Support Chatbot](https://github.com/ThuoBrian/AI-support-chatbot) and [Kenyan AI Financial Advisor](https://github.com/ThuoBrian/kenyan-AI-powered-financial-advisor) (Python). All projects are at [github.com/ThuoBrian](https://github.com/ThuoBrian).

---

## How I write Rust

- **Errors are part of the API.** Libraries get a `thiserror` enum with context, and binaries use `anyhow` at the edge.
- **Lints live in the manifest.** `unsafe_code = "forbid"`, `clippy::pedantic`, and `-D warnings` in CI.
- **Test where it ships.** CI runs on every OS the tool targets, with fixtures for the malformed input that real machines produce.

---

## Tech stack

**Rust:** tokio, axum, actix-web, reqwest, SQLx, rusqlite, serde, clap, ratatui, egui, thiserror, anyhow  
**Systems:** Linux, Windows, macOS, GitHub Actions, Docker, PostgreSQL, SQLite  
**Also:** Python (FastAPI, RAG), Go, Ollama

---

## Contact

- Email: [thuogachau@gmail.com](mailto:thuogachau@gmail.com)
- LinkedIn: [linkedin.com/in/brian-thuo-gachau](https://www.linkedin.com/in/brian-thuo-gachau)
- GitHub: [github.com/ThuoBrian](https://github.com/ThuoBrian)
