# Clickr — Cursor-Oriented AI Assistant

> **Domain:** Agentic AI
>
> A cross-platform, voice-driven, screen-aware Agentic AI companion that runs seamlessly on Windows, macOS, and Linux. Clickr lives in the corner of your screen—simply hold your customizable hotkey, speak your request, and watch an agentic pointing cursor fly across your displays to highlight, locate, and interact with the elements you refer to.

---

## 🚀 Overview

**Clickr** is a cross-platform, open-source reimplementation and evolution of the cursor-oriented assistant concept. Built on Electron, TypeScript, and React, Clickr brings multimodal desktop awareness and active cursor-based agent pointing to **Windows, macOS, and Linux** alike.

By continuously mapping screen pixels, detecting UI controls, and utilizing state-of-the-art vision LLMs, Clickr acts as your physical eyes on the operating system, bridging the gap between vocal commands and visual desktop interaction.

---

## ✨ Key Capabilities & Enhancements

Clickr extends the original cursor-oriented AI interaction model with an array of premium, agentic features:

### 🧠 Multimodal Reasoning & Agent Minds
*   **Flexible Providers:** Choose your reasoning backend on the fly. Fully supports:
    *   **Google Gemini** (via highly optimized, OpenAI-compatible endpoints)
    *   **OpenRouter** (accessing Claude 3.5 Sonnet, GPT-4o, and other top-tier models)
    *   **Groq** (for ultra-low latency reasoning)
*   **Local Models (Ollama):** Run completely offline and private LLMs. Pull and manage models directly from the Clickr control panel.
*   **Reasoning Depth Configuration:** Toggle between *Off*, *Medium*, and *Deep (extended thinking)* to manage latency and intelligence requirements.
*   **System Reply Tones:** Tailor the AI's communication style (*Concise*, *Friendly*, or *Detailed*) to match your workflow.

### 👁️ Desktop & Screen Awareness
*   **Multi-Display Overlay:** Seamlessly spans multiple monitors. The agent-controlled cursor follows your active mouse and target actions across display bounds.
*   **Real-time Element Detection:** Locates coordinates and UI elements to provide visual grounding.

### 🎙️ Advanced Input & Output
*   **Groq Whisper Transcription:** Ultra-fast, near-zero-latency voice translation with Whisper Large v3 and v3 Turbo.
*   **ElevenLabs TTS Synthesis:** Premium natural-sounding voice output with stability and speed sliders, plus speaker preset customization.
*   **Push-to-Talk (PTT) Hotkeys:** Register custom global hotkey bindings directly from the settings panel.

### 💾 Private Local Memory
*   **Local Chat History:** Securely saves all conversations onto your machine, fully browsable from the side panel.
*   **Infinite Context Management:** Automatic token budget monitors. Clickr auto-compacts older parts of the conversation into summaries, ensuring you never overflow context limits.
*   **On-Device Encryption:** Keeps API keys secure on your local keychain.

---

## 🛠️ Getting Started

### Prerequisites
*   Node.js (v20 or higher)
*   [Bun](https://bun.sh) (recommended) or `npm`

### Installation & Development
1. Clone the repository:
   ```bash
   git clone https://github.com/yourusername/clickr.git
   cd clickr
   ```
2. Install dependencies:
   ```bash
   bun install
   # or
   npm install
   ```
3. Spin up the Vite renderer and TypeScript watch servers:
   ```bash
   bun run dev
   # or
   npm run dev
   ```
4. In a separate terminal, launch the Electron window:
   ```bash
   bun run start
   # or
   npm run start
   ```

### Production Build & Packaging
Compile and package native installer bundles:
```bash
bun run package          # Build installer for the current OS
bun run package:win      # Build Windows executable (.exe via NSIS)
bun run package:mac      # Build macOS disk image (.dmg + .zip)
bun run package:linux    # Build Linux package (AppImage + .deb)
```

Releases are also produced automatically by GitHub Actions on every `v*` tag — see [`.github/workflows/build.yml`](.github/workflows/build.yml).

---

## ⚙️ Configuration

Configure your credentials by navigating to the corresponding panel tabs:

1.  **Mind:** Set your Reasoning Provider (Gemini, OpenRouter, Groq) and store API credentials.
2.  **Ear:** Choose between Groq Whisper or other transcription endpoints.
3.  **Voice:** Select ElevenLabs voice actors, adjust speed/stability ratios, and preview the sound.
4.  **Local Connections:** Configure local Ollama URL endpoints and pull models.

*All API keys and credentials are encrypted and stored locally on your device.*

---

## 📜 License & Attributions

Clickr is licensed under the [MIT License](LICENSE).


