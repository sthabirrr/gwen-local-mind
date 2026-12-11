# GWEN — Local-First AI Mind & Zero-Token Automation Workstation

> A self-improving local AI assistant and deterministic automation suite engineered for an 8 GB VRAM laptop GPU (RTX 4060).  
> **Author:** Sthavir Kiran Kulkarni · **Source Access:** Private (View-Only on Request) · **License:** All Rights Reserved

---

## 1. Problem Statement
Running AI agents purely in the cloud burns token quotas rapidly on repetitive browser clicks, locks personal knowledge in ephemeral chat threads, and fails offline — while naive local setups stall by trying to run oversized models on consumer laptop VRAM.

---

## 2. Proposed Solution
Build a hybrid local-first AI architecture anchored to a portable Markdown brain (`00_LUFF`): offload repetitive tasks to deterministic **zero-token Python scripts**, run quantized 7B–8B models and `faster-whisper` locally on RTX 4060 CUDA, and govern autonomous runs with immutable read-only backups and a self-healing watchdog.

---

## 3. What Was Created
- **Zero-Token Automation Suite:** Standalone Python stdlib & Playwright scripts including `vault_curator.py` (automated Obsidian link/orphan/YAML auditor), `reel_compiler.py` (`yt-dlp` + `ffmpeg` 3×2 keyframes + local transcription → reusable `SKILL.md` files), and `github_publish.py` (pre-commit secret-leak guard).
- **Self-Healing Autonomous Autopilot & Watchdog:** 5-minute zero-token local pulse (`autopilot_pulse.py`) paired with a 10-minute independent watchdog (`autopilot_watchdog.py`) and read-only start-of-session immutable snapshots.
- **Minimalist Control Window UI:** Local desktop/browser cockpit (`127.0.0.1`) for 1-click Start/Stop (`sleepmode` / `imback`), live provider usage telemetry, backup verification, and Morning Decision Report review.
- **Modular Core Package & Test Suite:** Structured Python package (`brain`, `memory`, `database` with SQLite FTS5, `voice` with Silero VAD / `faster-whisper` / Piper TTS, `tools`) verified by an automated `pytest` suite.

### Interface Preview

![GWEN — Local-First AI Mind & Zero-Token Automation Preview](./screenshots/preview-1.png)

---

## 4. Tools & Tech Stack

| Layer | Technologies Used |
| :--- | :--- |
| **Core & Automation** | `Python 3` · `SQLite (FTS5)` · `Playwright` · `yt-dlp` · `ffmpeg` · `Windows Task Scheduler` |
| **Local AI & Voice** | `Ollama (7B–8B Q4_K_M)` · `faster-whisper (CUDA)` · `Silero VAD` · `Piper TTS` · `nomic-embed-text` |
| **UI & Quality** | `HTML/CSS/JS Local Cockpit` · `pytest` · `Pre-Commit Secret Scanner` |

---

## 5. Top-Level Architecture Overview
GWEN separates **deterministic execution** (0 tokens, <1s local scripts) from **deep reasoning** (local Ollama / selective cloud calls). All skills and memory persist in flat-YAML Markdown so the entire brain remains 100% model-agnostic.

```mermaid
flowchart TD
    IN["Inputs (Saved Reels · Vault Notes · Control UI)"] --> ZERO["Zero-Token Layer (yt-dlp · ffmpeg · Playwright · Vault Curator)"]
    ZERO --> AI["Local RTX 4060 Inference (Ollama 7B-8B + faster-whisper CUDA)"]
    AI <--> BRAIN["Portable Obsidian Brain (Skills · Maps · State)"]
    WD["10-Min Watchdog + Immutable Read-Only Backups"] -. "monitors & protects" .-> ZERO
```

---

## 🔒 Protected Project Vault — Request Read-Only Access

To protect intellectual property and prevent unauthorized copying, full source repositories are kept **private**.  
Recruiters, hiring managers, and collaborators reviewing my resume can request **read-only, view-only access** (downloads and copying disabled) to curated files directly:

> **👉 [Request Read-Only Access to Curated Files & Previews](https://drive.google.com/drive/folders/15oJ5usyPoZ1tnyNvxWG5ERV_1GRM74bn?usp=sharing)**  
> *Included upon approval:* Curated system architecture docs, Control Window UI screenshots, test-suite summary, and selected read-only script excerpts.  
> *How it works:* Click the link → click **Request Access** → I review your request and click **Approve** → you receive view-only access directly.  
> *Prefer email or a live codebase walkthrough?* Reach me at [sthavirkk@gmail.com](mailto:sthavirkk@gmail.com) or [LinkedIn](https://www.linkedin.com/in/sthavir/).

---

<sub>Copyright © 2026 Sthavir Kiran Kulkarni. All Rights Reserved. See <a href="./LICENSE">LICENSE</a>.</sub>
