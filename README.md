<div align="center">
  <img src="./assets/banner.jpg" alt="InterviewPilot — Real-Time Desktop AI Copilot" width="100%" />

  <br />

  <h1>InterviewPilot</h1>
  <p><strong>Real-time desktop AI copilot for live interviews, meetings, and presentations.</strong></p>

  <p>
    <a href="https://github.com/yashpra22/InterviewPilot/blob/main/LICENSE"><img src="https://img.shields.io/badge/License-GPL--3.0-blue.svg" alt="License: GPL-3.0" /></a>
    <img src="https://img.shields.io/badge/Platform-Windows%20%7C%20macOS%20%7C%20Linux-0f172a.svg" alt="Platform" />
    <img src="https://img.shields.io/badge/Electron-30.x-47848F.svg?logo=electron&logoColor=white" alt="Electron" />
    <img src="https://img.shields.io/badge/STT-Gemini%20Live-4285F4.svg?logo=google&logoColor=white" alt="Gemini Live STT" />
    <img src="https://img.shields.io/badge/LLM-NVIDIA%20NIM-76B900.svg?logo=nvidia&logoColor=white" alt="NVIDIA NIM" />
  </p>

  <p>Built and maintained by <strong>Yash Prakash</strong> (<a href="https://github.com/yashpra22">@yashpra22</a>)</p>
</div>

---

## Highlights

- **Ultra-low-latency live transcription** — Uses Gemini Live's dedicated `gemini-transcribe-live-1` (`Modality.TEXT`) model for clean, fast real-time speech-to-text with zero audio-output bloat.
- **Fast streaming answers with automatic fail-safe fallback** — Primary answers stream from **NVIDIA NIM** (`nvidia/nemotron-3.5-lightning-30b-a3b` with `enable_thinking: false`), automatically falling back to `nvidia/nemotron-3.5-bolt-e4b` and then **Gemini HTTP** (`gemini-3.5-flash-lite`) with hard 5-second timeouts so a stalled endpoint never freezes your session.
- **Screen analysis** — One-click screen capture analyzed with `nvidia/nemotron-3.5-super-vl-120b-a12b` (or Groq / Gemini fallback).
- **Presentation & live Q&A mode** — Includes a quick `Presentation` button, auto-switching to interrupting live questions with scroll-to-top, and plain-prose spoken answers grounded in your **Custom Context** (or an optional local gitignored deck module).
- **Invisible always-on-top overlay** — Transparent window with content protection, click-through mode, and customizable global shortcuts.
- **Optional Local AI mode** — Supports offline `llama.cpp` + `whisper.cpp` inference on your machine.
- **Clean BYOK privacy** — Keys stay locally in your OS config folder (`interview-pilot-config`).

---

## Quick Start

### Prerequisites
- Node.js 18+ (Windows / macOS / Linux)
- A **Gemini API key** (for real-time `gemini-transcribe-live-1` transcription and fallback)
- An **NVIDIA NIM API key** (recommended for fastest streaming responses via `NVIDIA_API_KEY`)

### Setup & Run

```bash
git clone https://github.com/yashpra22/InterviewPilot.git
cd InterviewPilot
npm install
```

Set your NVIDIA NIM API key (PowerShell):

```powershell
$env:NVIDIA_API_KEY = "nvapi-your-key-here"
```

Or persist it on Windows:

```powershell
setx NVIDIA_API_KEY "nvapi-your-key-here"
```

Start the app:

```bash
npm start
```

Inside the app, enter your **Gemini API key**, choose a profile (`Interview`, `Presentation`, `Meeting`, `Sales`, `Negotiation`, or `Exam`), optionally paste your resume or slide notes into **Custom Context**, and start your session.

---

## Keyboard Shortcuts (Windows defaults)

| Action | Shortcut |
|---|---|
| Show / Hide window | `Ctrl + \` |
| Toggle click-through | `Ctrl + M` |
| Move window | `Ctrl + Arrow keys` |
| Scroll response up / down | `Ctrl + Shift + Up / Down` |
| Previous / Next response | `Ctrl + [ / ]` |
| Analyze screen / Next step | `Ctrl + Enter` |
| Emergency erase | `Ctrl + Shift + E` |

*(On macOS, `Cmd` / `Alt` equivalents are used automatically.)*

---

## Architecture

- `src/index.js` & `src/utils/window.js` — Electron main process, transparent overlay, screen protection, global shortcuts
- `src/utils/gemini.js` — `gemini-transcribe-live-1` real-time STT, NVIDIA NIM streaming + timeout/fallback chain, Groq & Gemini HTTP handlers, IPC bridge
- `src/utils/localai.js` & `src/utils/native-ai-runtime.js` — Optional local `whisper.cpp` + `llama.cpp` runtime
- `src/utils/renderer.js` — Audio capture (Windows loopback with DSP disabled for clean meeting audio, mic, Linux/macOS) and IPC wrapper (`window.interviewPilot`)
- `src/components/app/InterviewPilotApp.js` & `src/components/views/*` — Lit web-component overlay UI
- `src/storage.js` — Local config, preferences, credentials, and usage storage under `interview-pilot-config`

### Custom Presentation Deck (Optional)
In `Presentation` mode, paste your slide notes directly into **Custom Context** in AI Settings. For instant offline slide navigation inside the overlay, you can also provide an optional local gitignored module (`src/utils/local-deck.js` or `src/utils/equilibrain.js`) exporting `handlePresentationCommand(text)` and `getPresentationSystemPrompt()`.

---

## Packaging

```bash
npm run package
npm run make
```

---

## License & Upstream Notice

**InterviewPilot** is released under the **GNU General Public License v3.0 (GPL-3.0)** — see [LICENSE](./LICENSE).

This project is a modified and rebranded derivative based on the open-source GPL-3.0 project [`sohzm/cheating-daddy`](https://github.com/sohzm/cheating-daddy). Local prebuilt `whisper.cpp` / `llama.cpp` binaries downloaded on demand by `src/utils/native-ai-runtime.js` currently reference the upstream v0.7.0 release until hosted under `yashpra22/InterviewPilot` releases. The upstream hosted cloud service has been disabled in this repository.

---

**Author:** Yash Prakash — [github.com/yashpra22](https://github.com/yashpra22)
