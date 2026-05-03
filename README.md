# Voice Agent

Scaffolding for a real-time voice AI agent — telephony + WebRTC integration target.

## Goal

Build a low-latency voice assistant capable of:

- Inbound and outbound calling
- Real-time speech-to-text → LLM → text-to-speech loop
- Multi-turn conversation with tool use and RAG grounding

## Planned Stack

- **LiveKit** — WebRTC media + agents framework
- **Twilio** — telephony bridge
- **FastAPI** — backend orchestration
- **LangChain / LangGraph** — conversation state and routing
- **Whisper** — speech recognition
- **Redis** — session and rate-limit store

## Status

Repository scaffold. Implementation details and runnable code coming as the project takes shape.

## Author

Built by [Deepakshi Sharma](https://www.linkedin.com/in/deepakshi-sharma-865068270/).
