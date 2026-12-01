# First Voice Agent — Groq + Edge TTS

![Python](https://img.shields.io/badge/Python-3.x-blue?logo=python) ![Groq](https://img.shields.io/badge/LLM-Groq-black) ![Streamlit](https://img.shields.io/badge/Web%20UI-Streamlit-FF4B4B)

A small voice assistant with two entry points: a local microphone application and a Streamlit web interface. It uses **Groq Cloud** for language-model responses and **Microsoft Edge TTS** for speech output.

## Components
- `main.py` — local microphone assistant using SpeechRecognition, pygame and edge-tts.
- `app.py` — Streamlit interface with audio upload, transcription and browser playback.
- `agent.py` — Groq chat-completion wrapper.
- `voice_agent.py` / `test_tts.py` — helper scripts for voice/TTS experiments.

## Voice interaction flow

```mermaid
flowchart TD
 U[User speaks] --> MIC[Microphone or audio upload]
 MIC --> STT[Speech recognition / transcription]
 STT --> LLM[Groq chat completion]
 LLM --> TEXT[Assistant response text]
 TEXT --> TTS[Edge TTS]
 TTS --> AUDIO[Audio playback]
```

## Requirements
- Python version compatible with `requirements.txt`.
- Groq API key.
- Microphone and audio output for local voice mode.
- Internet access for Groq and Edge TTS services.

## Installation

```bash
git clone https://github.com/M-Abdullah-Shahzad/1st-voice-agent.git
cd 1st-voice-agent
python -m venv .venv
```

Activate:

```powershell
# Windows PowerShell
.\.venv\Scripts\Activate.ps1
```

```bash
# macOS/Linux
source .venv/bin/activate
```

Install dependencies:

```bash
pip install -r requirements.txt
```

## Configure credentials
Copy `.env.example` to `.env` and set the Groq key using the variable name shown in that example:

```powershell
Copy-Item .env.example .env
```

Do not commit `.env` or paste API keys into source code.

## Run

Local microphone mode:

```bash
python main.py
```

Streamlit web mode:

```bash
streamlit run app.py
```

## Test cases

The repository includes helper scripts such as `test_tts.py`; no comprehensive automated test suite is documented.

| Scenario | Expected behaviour |
|---|---|
| Microphone input | Speech is captured when microphone permissions/device are available |
| Clear speech | Speech recognition returns text |
| Groq request | Assistant text is returned with valid credentials and connectivity |
| TTS | Generated speech audio can be played |
| No microphone | Application reports or handles unavailable input |
| Missing API key | Configuration issue is reported without exposing secrets |
| Streamlit mode | Web interface starts and accepts supported audio input |

These are validation scenarios, not claimed test results.

## Troubleshooting
- Check Windows microphone permissions and selected input device.
- Confirm the Groq key variable matches `.env.example` and is valid.
- Check internet connectivity for cloud inference and Edge TTS.
- If audio playback fails, verify the system output device and pygame/audio dependencies.

## Limitations
Recognition quality depends on microphone quality, background noise and the speech-recognition service. Cloud calls require internet access. Do not assume offline operation.

## License
See repository for licensing terms.
