# Daniil Shevchenko

**Python Backend & Automation Developer** based in Almaty, Kazakhstan.  
Focused on asynchronous Python, PostgreSQL, Linux audio/system tooling, Telegram ecosystems, and multi-model AI integrations.

> Open to **Software Engineering Internships / Production Practice** and **Junior Python / Backend / Full-Stack** roles (Almaty / Hybrid / Remote).

---

## Tech Stack

| Domain | Technologies |
| :--- | :--- |
| **Backend & Async** | Python (`aiohttp`, `aiogram 3.x`, `Telethon`, `Flask`), REST APIs, WebSockets, SQLite |
| **Databases & Security** | PostgreSQL (Supabase), Row-Level Security (RLS), `FOR UPDATE` locking, `bcrypt`, CSPRNG |
| **AI & Audio Processing** | ONNX Runtime (`DeepFilterNet3`, `YAMNet`), Multi-LLM orchestration, Prompt Chaining, STT (`pydub`, `SpeechRecognition`) |
| **Web & Automation** | HTML, CSS, JavaScript, Chrome Extensions (MV3), ETL / CSV processing, Cloud Hosting |
| **Systems & Other** | Linux (Arch Linux, Ubuntu, PipeWire), PyQt6, Git, C++ (basics) |

---

## Featured Projects

### 1. [SoundDJ-AI-Mixer-5.1](https://github.com/Chaek1403/SoundDJ-AI-Mixer-5.1)
Real-time stereo-to-5.1 surround audio upmixer and DSP processor built for Linux.
- **Architecture:** Low-latency audio routing over **PipeWire** with a desktop control UI in **PyQt6**.
- **ML Pipeline:** Real-time inference via **ONNX Runtime** integrating **DeepFilterNet3** (speech enhancement/denoising) and **YAMNet** (audio event classification) for adaptive channel mixing.

### 2. Scout CRM — [Live Demo](https://scout-srm.s140301228.workers.dev)
Full-stack CRM platform with Telegram bot integration and automated data ingestion.
- **Database & Concurrency:** Built on **Supabase PostgreSQL** with strict **Row-Level Security (RLS)**, `bcrypt` hashing, CSPRNG token generation, and `SELECT ... FOR UPDATE` row-level locking to prevent race conditions.
- **Services:** Cloud-hosted Mobile-First web interface, asynchronous **aiogram 3.x** Telegram bot for onboarding/admin, and Python GUI/CLI utilities for cleaning and normalizing CSV datasets.

### 3. Zetta AI Ecosystem & [Zetta Hikka AI Suite (VAWEIRR)](https://github.com/Chaek1403/VAWEIRR)
Multi-model LLM integration ecosystem (Telegram bot + API + Hikka userbot module suite, 2022–2026).
- **Orchestration:** Unified routing across **34–70+ LLM models** with provider fallback, rate limiting, SQLite state storage, and multimodal / voice STT (`pydub` + `SpeechRecognition`) support.
- **Multi-Stage Prompt Chaining:** 3–4-stage processing pipelines (`Telethon` + `aiohttp`) over chunked `.txt` knowledge bases to handle complex tasks within 128k context constraints (including automated code generation, testing, security review, and `.py` module export).
- **Autonomous Agents:** Context-isolated auto-responder with per-chat memory/filtering and buffered conversational agents.

### 4. Ctrl-Z Web Studio — [ctrl-z-kz.vercel.app](https://ctrl-z-kz.vercel.app)
Commercial web development and full-cycle delivery for small and medium businesses.
- **Featured Case:** [aztecs.kz](https://aztecs.kz) — production website for a 2-branch business with ongoing feature development and client-driven customizations.
- **Focus:** Fast Mobile-First frontends, responsive layouts, and lightweight web backends.

---

## Experience
- **Auditor — IntelSide Analytics (Astana Hub Participant)** *(Jun 2026 – Sep 2026)*  
  Field retail data verification and structured reporting under strict SLA deadlines.

---

## Languages & Contact

- **Languages:** Russian (Native), English (B1), Kazakh (B1)
- **Telegram:** [@procot1](https://t.me/procot1)
- **Email:** [s140301228@gmail.com](mailto:s140301228@gmail.com)
- **Portfolio:** [ctrl-z-kz.vercel.app](https://ctrl-z-kz.vercel.app)
