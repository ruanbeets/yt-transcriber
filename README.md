# YT-Transcriber

A fast, local-first tool to extract transcripts from YouTube videos or playlists and optionally generate concise summaries using a lightweight local LLM.

Designed to start as a **personal power-user tool** and scale into a **professional, monetizable application**.

---

## Core Features (v1)

- Paste a YouTube **video or playlist URL**
- Automatically download **auto-generated captions** (VTT)
- Clean captions into **plain text transcripts**
- One-click GUI workflow
- Fully local (no cloud, no APIs)

Optional (early-stage):
- Lightweight local LLM for summaries and explanations

---

## Project Goals

- **Speed first**: caption-based transcription when available
- **Local-first**: works offline after setup
- **Modular architecture**: GUI, transcription, cleaning, and LLM are isolated
- **Scalable foundation**: CLI, batching, Whisper fallback, and monetization-ready

---

## Architecture Overview

GUI
↓
Controller
↓
Transcriber (yt-dlp)
↓
Cleaner (VTT → TXT)
↓
Optional LLM (Summarize / Explain)


Each layer is intentionally decoupled to allow:
- CLI support
- Web or background workers
- Multiple LLM backends
- Future licensing / feature gating

---

## Repository Structure
YT-TRANSCRIBER/
├── app/
│ ├── main.py # Application entry point
│ ├── gui.py # GUI layer (Tkinter)
│ ├── controller.py # Workflow orchestration
│ ├── transcriber.py # yt-dlp integration
│ ├── cleaner.py # Caption cleanup logic
│ ├── config.py # Central configuration
│ ├── utils.py # Shared helpers
│ │
│ └── llm/
│ ├── engine.py # Local LLM runtime abstraction
│ ├── prompts.py # Prompt templates
│ ├── summarizer.py# High-level LLM tasks
│ └── models/ # Model storage (not committed)
│
├── scripts/ # Headless / debug utilities
├── output/ # Generated transcripts
├── assets/ # Icons and UI assets
├── tests/ # Unit tests
├── requirements.txt
└── README.md

## Requirements

- Python 3.10+
- `yt-dlp`
- FFmpeg (must be available on PATH)
- Optional: local GGUF model + `llama-cpp-python`

Install dependencies:
```bash
pip install -r requirements.txt

