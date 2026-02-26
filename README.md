![Vocalis - Speech-to-Speech AI Assistant](https://lex-au.github.io/Vocalis/Vocalis_Header.png)

# Vocalis

[![License: Apache 2.0](https://img.shields.io/badge/License-Apache%202.0-blue.svg)](https://opensource.org/licenses/Apache-2.0)
[![React](https://img.shields.io/badge/React-18-61DAFB.svg?logo=react&logoColor=white)](https://reactjs.org/)
[![FastAPI](https://img.shields.io/badge/FastAPI-0.109.2-009688.svg?logo=fastapi&logoColor=white)](https://fastapi.tiangolo.com/)
[![Whisper](https://img.shields.io/badge/Whisper-Faster--Whisper-yellow.svg)](https://github.com/guillaumekln/faster-whisper)
[![Python](https://img.shields.io/badge/Python-3.10-3776AB.svg?logo=python&logoColor=white)](https://www.python.org/)

A sophisticated speech-to-speech AI assistant built on a modern React + FastAPI stack. Vocalis delivers a hyper-responsive, low-latency conversational experience with real-time audio streaming, barge-in interruption, vision understanding, and persistent session management.

> **Author**: Muhammad Muazzain — [muhammadmuazzain07@gmail.com](mailto:muhammadmuazzain07@gmail.com)

---

## Demo Video

[![Watch the demo](https://lex-au.github.io/Vocalis/Demonstration_Video.png)](https://www.youtube.com/watch?v=2slWwsHTNIA)

---

## Changelog

**v1.5.0** — Vision Update *(April 12, 2025)*
- Added image analysis powered by SmolVLM-256M-Instruct
- Seamless image upload and multi-modal conversation support
- Advanced session management (save, load, rename, delete)
- Cleaner UI with central call button and simplified sidebar

**v1.0.0** — Initial Release *(March 31, 2025)*
- Real-time barge-in interruption for natural conversation flow
- Ultra low-latency audio streaming with adaptive buffering
- AI-initiated greetings and silence-based follow-ups
- Dynamic state-aware visual feedback system
- CUDA acceleration with CPU fallback

---

## Features

### Conversation Capabilities
- **Barge-In Interruption** — interrupt the AI mid-speech naturally, just like a real conversation
- **AI-Initiated Greetings** — the assistant opens the conversation automatically
- **Silence-Based Follow-Ups** — detects when you go quiet and keeps the conversation going
- **Persistent Memory** — maintains full context throughout a session
- **Image Understanding** — upload an image and discuss it in natural speech
- **Session Management** — save, load, and organise conversations with custom titles

### Performance
- **Sub-500ms End-to-End Latency** — immediate response perception
- **Streaming Audio** — playback begins before the full response is generated
- **Adaptive Buffering** — buffer size adjusts dynamically to network conditions
- **WebSocket Protocol** — bidirectional real-time audio streaming
- **Parallel Processing** — multi-stage concurrent pipeline

### Interface
- **Assistant Orb** — animated visual that reflects listening, thinking, and speaking states
- **Live Transcription** — real-time display of recognised speech
- **Dark Cosmic Theme** — clean, eye-friendly design
- **Smooth State Transitions** — fluid CSS animations with hardware acceleration

---

## Quick Start

### Prerequisites

**Windows**
- Python 3.10+ in your PATH
- Node.js and npm

**macOS**
- Python 3.10+
- Node.js via Homebrew:
  ```bash
  brew install node
  ```
- Apple Silicon note: if you hit PyTorch errors, run `pip install torch` first

### One-Click Setup

**Windows**
```
1. Run setup.bat          (one-time setup — choose CUDA or CPU)
2. Run run.bat            (starts frontend + backend)
3. Run install-deps.bat   (if you need to refresh dependencies later)
```

**macOS / Linux**
```bash
chmod +x *.sh
./setup.sh        # one-time setup
./run.sh          # start servers
./install-deps.sh # refresh dependencies if needed
```

### Manual Setup

**Backend**
```bash
cd backend
python -m venv env
source env/bin/activate        # Windows: .\env\Scripts\activate
pip install -r requirements.txt

# Optional CUDA support
pip install torch torchvision torchaudio --index-url https://download.pytorch.org/whl/cu124

python -m backend.main
```

**Frontend**
```bash
cd frontend
npm install
npm run dev
```

---

## Personalisation

After launching, open the sidebar and go to **Settings → Preferences**:

- **Your Name** — personalises greetings
- **System Prompt** — modify the AI's behaviour for your use case; restore default any time
- **Vision Toggle** — enable/disable image analysis capability

Settings persist automatically between sessions.

---

## External Services

Vocalis uses OpenAI-compatible API endpoints for both LLM and TTS — you can swap these for any compatible service.

**Language Model**
By default connects to [LM Studio](https://lmstudio.ai/) running locally at `127.0.0.1:1234`. For best results, I recommend the purpose-built `Vocalis-Q4_K_M.gguf` model — a fine-tuned LLaMA 3 8B Instruct optimised for low-latency, immersive conversational speech.

**Text-to-Speech**
Works out of the box with [Orpheus-FASTAPI](https://github.com/Lex-au/Orpheus-FastAPI) for expressive, high-quality voices. For maximum speed, [Kokoro-FastAPI](https://github.com/remsky/Kokoro-FastAPI) is a faster alternative.

Configure both endpoints in `backend/.env`.

---

## Architecture

```mermaid
graph TB
    subgraph "Frontend (React)"
        AudioCapture[Audio Capture]
        AudioVisualizer[Audio Visualizer]
        WebSocket[WebSocket Client]
        AudioOutput[Audio Output]
        UIState[UI State Management]
        ImageUpload[Image Upload]
        SessionManager[Session Manager]
    end

    subgraph "Backend (FastAPI)"
        WSServer[WebSocket Server]
        VAD[Voice Activity Detection]
        WhisperSTT[Faster Whisper STT]
        LLMClient[LLM Client]
        TTSClient[TTS Client]
        AudioProcessing[Audio Processing]
        VisionService[SmolVLM Vision]
        StorageService[Conversation Storage]
        EnvConfig[Environment Config]
    end

    subgraph "Local API Services"
        LLMEndpoint["LLM API (127.0.0.1:1234)"]
        TTSEndpoint["TTS API (localhost:5005)"]
    end

    subgraph "Storage"
        SessionFiles["Session JSON Files"]
    end

    AudioCapture -->|Audio Stream| WebSocket
    ImageUpload -->|Image Data| WebSocket
    SessionManager -->|Session Commands| WebSocket
    WebSocket <-->|WebSocket| WSServer
    WSServer --> VAD
    VAD --> WhisperSTT
    WhisperSTT --> LLMClient
    WSServer --> VisionService
    VisionService --> LLMClient
    WSServer --> StorageService
    StorageService <--> SessionFiles
    LLMClient --> LLMEndpoint
    LLMEndpoint --> LLMClient
    LLMClient --> TTSClient
    TTSClient --> TTSEndpoint
    TTSEndpoint --> TTSClient
    TTSClient --> WSServer
    WSServer --> WebSocket
    WebSocket --> AudioOutput
```

---

## Latency Benchmarks

Vocalis achieves real-time responsiveness using Faster-Whisper with the `base.en` model at beam size 2:

| Component | Time |
|-----------|------|
| ASR (speech recognition) | ~0.43s |
| LLM response generation | ~0.18s |
| **Total round-trip** | **~0.61s** |

Real log sample:
```
INFO: Processing audio with duration 00:02.229
INFO: Transcription completed in 0.51s: "Hi, how are you doing today?"
INFO: TTS response received after 0.16s — 390102 bytes
```

**Model tuning options** (`backend/.env` → `WHISPER_MODEL`):

| Model | Beam Size | ASR Time | Accuracy |
|-------|-----------|----------|----------|
| tiny.en | 1 | ~0.01s | Lower |
| base.en | 2 | ~0.03s | Good |
| small.en | 3 | ~0.10s | Better |
| medium.en | 4 | ~0.25s | Very Good |
| large | 5 | ~0.50s | Best |

---

## Session Management

Conversations are saved as JSON files with UUID identifiers. The session system supports:

- Save current conversation with a custom title
- Load any previous session and resume context
- Edit session titles and delete unwanted sessions
- Async file I/O — no performance impact during conversation

---

## Image Analysis

1. Click the vision button in the interface
2. Select an image (up to 5MB)
3. The SmolVLM model processes it and adds the description to conversation context
4. Ask questions about the image naturally in speech — the agent maintains visual awareness throughout

---

## Project Structure

```
Vocalis/
├── backend/
│   ├── .env
│   ├── main.py
│   ├── config.py
│   ├── requirements.txt
│   ├── services/
│   │   ├── conversation_storage.py
│   │   ├── llm.py
│   │   ├── transcription.py
│   │   ├── tts.py
│   │   └── vision.py
│   └── routes/
│       └── websocket.py
├── frontend/
│   └── src/
│       ├── components/
│       │   ├── AssistantOrb.tsx
│       │   ├── BackgroundStars.tsx
│       │   ├── ChatInterface.tsx
│       │   ├── PreferencesModal.tsx
│       │   ├── SessionManager.tsx
│       │   └── Sidebar.tsx
│       ├── services/
│       │   ├── audio.ts
│       │   └── websocket.ts
│       └── App.tsx
├── conversations/
├── setup.bat / setup.sh
├── run.bat / run.sh
└── README.md
```

---

## Tech Stack

| Layer | Technology |
|-------|-----------|
| Frontend | React 18, TypeScript, Vite, TailwindCSS |
| Backend | FastAPI, Python 3.10, Uvicorn |
| Speech Recognition | Faster-Whisper (base.en, beam size 2) |
| Voice Synthesis | Orpheus-FASTAPI / Kokoro-FastAPI |
| Vision | SmolVLM-256M-Instruct |
| Audio Protocol | WebSocket, Web Audio API (44.1kHz, 16-bit PCM) |
| Session Storage | Async JSON files, UUID-based |

---

## Contact

**Muhammad Muazzain**
[muhammadmuazzain07@gmail.com](mailto:muhammadmuazzain07@gmail.com)

---

## License

Licensed under the [Apache License 2.0](https://opensource.org/licenses/Apache-2.0).