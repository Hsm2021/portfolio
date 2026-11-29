<div align="center">

# 👋 Hi, I'm Amir Hesam Teymoori

### Software developer · Applied AI · Computer Vision · Mobile & Systems

*Ten selected projects, picked from more than sixty I have written. 2025 – 2026.*

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Kotlin](https://img.shields.io/badge/Kotlin-7F52FF?style=for-the-badge&logo=kotlin&logoColor=white)
![Java](https://img.shields.io/badge/Java-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)
![C#](https://img.shields.io/badge/C%23-512BD4?style=for-the-badge&logo=dotnet&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![Android](https://img.shields.io/badge/Android-3DDC84?style=for-the-badge&logo=android&logoColor=white)

<br>

### 📄 [**Open the full portfolio (PDF)**](Portfolio-1.pdf)

📍 Zanjan, Iran · ✉️ [hesamtymoory@gmail.com](mailto:hesamtymoory@gmail.com)

</div>

---

## 🧭 About

I build software that solves real problems with a non-trivial technical idea: small local language models, computer vision, accessibility on mobile, and low-level Windows programming.

Every project here was designed, built and tested by me. Some were developed with the help of AI coding assistants. The PDF explains what each system does and why its design works.

> 🔒 Source code is not published here. **I can show any project live or share its code for verification on request.**

## 🎯 Focus areas

| | |
|---|---|
| 🧠 **Applied AI** | Small, local language models, tool-calling agents, search guided by scoring functions |
| 👁️ **Computer vision** | Perspective correction, pixel-grid recovery, neural background removal |
| 📱 **Mobile & accessibility** | Android services, haptic Morse output for deafblind users |
| 🪟 **Systems programming** | C#, Win32 overlays, Windows UI Automation |
| 🎞️ **Media pipelines** | Video rendering with FFmpeg filter-graph compilation |
| 🔐 **Secure design** | Server-side API keys, end-to-end AES-256 + HMAC, human approval of agent actions |

## 🚀 Projects

| # | Project | What it does | Main tech |
|:-:|---|---|---|
| 1 ⭐ | **LLM-Guided Procedural 3D Generation** | A 7B local LLM writes a ~60-token recipe, a deterministic engine builds the 3D model. A geometry critic scores results (0–100) and keeps the best | Python, local LLM, WebGL |
| 2 | **Nanai** | AI assistant with a **deafblind accessibility mode**: answers delivered as vibrotactile Morse code, controlled with volume keys | Android (Java), PHP |
| 3 | **CapCut Exporter** | Renders video projects without the editor by compiling the timeline into a single FFmpeg filter graph | Python, FFmpeg |
| 4 | **Capri** | Hands-free voice agent with on-device speech recognition and TTS, including Persian | Kotlin, ONNX |
| 5 | **Pixel-Grid Image Recovery** | Reconstructs the exact original pixel grid from a blurry, distorted photo | Python, NumPy, Pillow |
| 6 | **Ghost AI** | Local-first desktop agent that sees the screen and acts, with manual approval for every action | Python, llama.cpp, UI Automation |
| 7 | **DeskDoodle** | Shared drawing on the desktop with end-to-end encryption, in a 270 KB executable | C#, MQTT, Java |
| 8 | **Crypto Signal Research Bot** | Research system combining XGBoost and LLM judgement on market-structure setups | Python, XGBoost, CCXT |
| 9 | **Stamp Cutter** | Cuts stamps, signatures and logos out of scans and photos as transparent PNGs | Python, OpenCV, ONNX |
| 10 | **NeonShell** | Animated neon window frames for Windows with a one-click exact rollback | C#, PowerShell, Win32 |

<details>
<summary><b>⭐ Flagship: LLM-Guided Procedural 3D Generation</b></summary>

<br>

**Problem.** A 7-billion-parameter model cannot reliably keep track of coordinates, symmetry, pivots and texture layout when asked to write a whole 3D model file.

**Idea.** The model only decides *what parts* an object has. A deterministic engine computes every number: it places the cubes, builds the bone hierarchy, packs the UV atlas, paints a procedural texture and exports the model formats.

- Grammar-constrained sampling, so the model cannot produce malformed output
- Geometry critic: silhouette match, connectivity (union-find), symmetry (IoU under reflection), proportions
- Search instead of bigger prompts: several samples, keep the best, repair only if the score improves
- Runs fully offline (LM Studio, Ollama, llama.cpp) with a built-in browser 3D editor
- 68+ automated tests. Measured result on a real case: score **90.0 → 99.2**, 3 pieces → 1

</details>

<details>
<summary><b>♿ Nanai: accessibility and security</b></summary>

<br>

- **Assist mode** runs as an Android foreground service, so it keeps working with the screen off and the phone in a pocket
- Persian has no Morse alphabet, so the model writes Persian in Latin letters (Finglish), which can then be vibrated
- **No API key is shipped in the app.** An APK is a ZIP and secrets inside it can be extracted, so the app holds only a per-user token and a small PHP backend keeps the real key
- ~28k lines of hand-written code, a signed release build and an admin panel

</details>

<details>
<summary><b>🔐 DeskDoodle: networking and cryptography</b></summary>

<br>

- Transparent, click-through overlay. Drawings appear at the same time on a friend's screen
- No server required: public MQTT-over-WebSocket brokers with automatic failover
- All packets protected with **AES-256 + HMAC** using a key derived from the room code, so the broker only sees noise
- Uses zero CPU when idle. An Android client follows the same protocol

</details>

## 🛠️ Skills shown across the projects

| Area | Where |
|---|---|
| AI / LLM system design | Constrained generation, best-of-N search, tool-calling agents, multi-agent split (1, 2, 4, 6, 8) |
| Algorithms & geometry | UV atlas packing, union-find, IoU symmetry, Douglas–Peucker, speed-curve integration (1, 3) |
| Computer vision | Perspective correction, pixel-grid recovery, neural segmentation (5, 9) |
| Speech & audio | On-device ASR/TTS, voice-activity detection, streaming audio (2, 4) |
| Security engineering | Keys kept on the server, AES-256 + HMAC, human approval of agent actions (2, 6, 7) |
| Systems & native code | Win32 overlays, UI Automation, non-destructive theming, USB packaging (6, 7, 10) |
| Testing | 68+ tests in project 1, 22 in project 3, visual regression sheets in project 5 |

## 📬 Contact

- ✉️ **Email:** [hesamtymoory@gmail.com](mailto:hesamtymoory@gmail.com)
- 📍 **Location:** Zanjan, Iran

<div align="center">

*© Amir Hesam Teymoori, 2026. All projects are my own, unpublished work. All rights reserved.*

</div>
