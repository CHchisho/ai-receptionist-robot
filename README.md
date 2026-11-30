# AI Receptionist (Lena)

Tablet web app and local backend for the Nokia Espoo Innovation Garage receptionist.

Lena listens to a visitor, finds the answer from approved documents, URLs, the demo/event catalog or the indoor location list, and answers with text and speech. All AI processing (speech-to-text, LLM, embeddings, vector search, text-to-speech) runs locally.

## Where to start

| If you want to…                                         | Read                                                                 |
| ------------------------------------------------------- | -------------------------------------------------------------------- |
| Understand what the project does and how it works       | [DOCS.md](DOCS.md) (requirements status, architecture, data flow)    |
| Run the app                                             | [Quick start](#quick-start-docker) below                             |
| Work on the UI without downloading models               | [Mock mode](#mock-mode-no-models)                                    |
| Change code                                             | [Project layout](#project-layout) and [Tests](#tests)                |
| See how the models were chosen                          | [backend/eval/](backend/eval/) and DOCS.md section 9                 |

## Quick start (Docker)

This is the supported way to run the full voice pipeline:
speech → Whisper STT → Qdrant retrieval → Ollama LLM → Piper or Chatterbox TTS → on-screen text and audio.

macOS / Linux:

```bash
cp .env.example .env
docker compose up --build
```

Windows (PowerShell):

```powershell
copy .env.example .env
docker compose up --build
```

On a machine with an NVIDIA GPU and `nvidia-container-toolkit`, add the GPU overlay so Ollama, Whisper and Chatterbox can use CUDA:

```bash
docker compose -f docker-compose.yml -f docker-compose.gpu.yml up --build
```

`WHISPER_DEVICE=auto` and `CHATTERBOX_DEVICE=auto` fall back to CPU when the container has no GPU.

| Address                           | What                         |
| --------------------------------- | ---------------------------- |
| http://localhost:5173             | Reception tablet UI          |
| http://localhost:5173/admin       | Admin panel for staff        |
| http://localhost:8000/api/docs    | Interactive API docs         |
| http://localhost:8000/api/v1/health | Health check and active providers |

The first start downloads models into Docker volumes (Ollama LLM, embedding model, Whisper, TTS voices). This can take several minutes. Later starts reuse the cache.

On startup the backend indexes `knowledge/documents/` and the seed URLs (`KNOWLEDGE_URLS`) into Qdrant and seeds example demos, events and locations into SQLite (`knowledge/app.sqlite`).

Hot reload: the backend (`uvicorn --reload`) and the frontend (Vite) watch the bind-mounted source. On Windows, polling is enabled so edits are picked up inside Docker Desktop.

### Settings

All configuration is in the project-root `.env` (template: `.env.example`). Docker Compose, the FastAPI backend and Vite all read it. Compose only overrides hostnames and model paths that differ inside containers (`OLLAMA_BASE_URL`, `QDRANT_URL`, `PIPER_MODEL_PATH`, `PIPER_MODEL_PATH_FI`, Vite proxy target). The full list of settings is in DOCS.md section 10.

### Choosing the TTS engine

`.env.example` sets `TTS_PROVIDER=piper`.

- **Piper** – fast, runs well on CPU. Separate voices for English (`PIPER_MODEL_PATH`, `en_US-lessac-medium`) and Finnish (`PIPER_MODEL_PATH_FI`, `fi_FI-harri-medium`). Missing `.onnx` / `.onnx.json` files are downloaded on startup.
- **Chatterbox Multilingual** – `TTS_PROVIDER=chatterbox`. One voice for English, Finnish and the other languages the model supports. Needs a GPU to be fast. Weights download from Hugging Face on first start. Leave `CHATTERBOX_REFERENCE_WAV` empty to clone the female Piper Lessac voice, or point it at a ~10 second recording to clone a different speaker. `CHATTERBOX_CFG_WEIGHT=0` keeps the reference clip's accent out of Finnish speech.

### Mock mode (no models)

For UI work you can skip all models. Set the providers you do not need to `mock` in `.env`:

```env
LLM_PROVIDER=mock
STT_PROVIDER=mock
TTS_PROVIDER=mock
RAG_PROVIDER=mock
```

The mock providers need no models: mock STT always returns the text "transcribed question", mock RAG finds nothing (so knowledge questions get the "I don't know" reply), mock LLM returns "AI answer" and mock TTS returns no audio. Navigation and demo/event answers still work, because they come from SQLite. The UI and the admin panel can be used without Ollama, Qdrant, Whisper or a TTS engine.

## Local start without Docker

Use the same project-root `.env`. Run the backend and the frontend in two terminals. Ollama and Qdrant must be reachable at `OLLAMA_BASE_URL` and `QDRANT_URL` unless the matching providers are set to `mock`.

### Backend (Python 3.11)

macOS / Linux:

```bash
cd backend
python3.11 -m venv .venv
source .venv/bin/activate
pip install -e ".[dev]"
uvicorn app.main:app --reload --port 8000
```

Windows (PowerShell):

```powershell
cd backend
python -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -e ".[dev]"
uvicorn app.main:app --reload --port 8000
```

Extra requirements for the real providers:

- `LLM_PROVIDER=ollama` – install [Ollama](https://ollama.com). The backend waits for Ollama at startup and pulls `OLLAMA_MODEL` if it is missing.
- `STT_PROVIDER=whisper` – install `ffmpeg` on `PATH`. The Whisper model (`WHISPER_MODEL_SIZE=medium`) downloads from Hugging Face on first load.
- `TTS_PROVIDER=chatterbox` – install the extra: `pip install -e ".[chatterbox]"`.

### Frontend

```bash
cd frontend
npm install
npm run dev
```

Open http://localhost:5173. Vite proxies `/api` to the backend (`VITE_API_PROXY_TARGET`, default `http://localhost:8000`).

## Tests

Backend tests use mock providers and an in-memory Qdrant, so no models are needed:

```bash
cd backend
pytest
```

Frontend type check and production build:

```bash
cd frontend
npm run build
```

CI (`.github/workflows/ci.yml`) runs both on every pull request.

## Project layout

```
backend/
  app/
    api/v1/          HTTP routes (conversation, knowledge, demos/events, navigation,
                     kiosk settings, history, feedback, health)
    core/            settings, provider composition, startup bootstrap
    schemas/         request/response models
    services/
      conversation.py  question routing and answer orchestration
      catalog.py       demo/event catalog
      knowledge/       source ingest (files, URLs) and the source list
      navigation/      indoor locations (SQLite)
      llm/             base + mock + Ollama
      rag/             base + mock + Qdrant
      stt/             base + mock + faster-whisper
      tts/             base + mock + Piper + Chatterbox
      feedback.py      visitor feedback store
      venue_name.py    official venue name rewriting
  tests/             pytest suite
  eval/              STT and LLM benchmarks
knowledge/
  documents/         seed and uploaded knowledge files
  app.sqlite         app database (created on first start)
frontend/src/
  app/               router
  pages/             reception (/) and admin (/admin)
  features/
    conversation/    chat UI, ask flow, sentence-by-sentence speech playback
    voice/           microphone capture with auto-stop, STT upload, TTS playback
    knowledge/       admin: knowledge sources
    content/         admin: demos and events
    map/             admin: indoor locations
    history/         admin: chat history and prompts
    feedback/        survey form and admin feedback list
    qr/              QR code display for links
  shared/            HTTP client, config, types, icons
```

LLM, STT, TTS and RAG use the same swap pattern: `base.py` defines the interface (`Protocol`), `mock.py` is a stub and the real adapter (`ollama.py`, `whisper.py`, `piper.py`, `chatterbox.py`, `qdrant.py`) is selected in `.env`. See DOCS.md section 3.

## How a request flows

1. `RecordButton` records with `MediaRecorder` and stops after 3 s of silence (or a tap) → `POST /api/v1/conversation/transcribe` → text and language.
2. The text (or typed input) → `POST /api/v1/conversation/ask` → `ConversationService` routes the question: navigation → demo/event catalog → RAG. With no facts it returns a fixed "I don't know" reply; otherwise Ollama writes the answer.
3. The UI shows the answer, links (QR codes) and any route or demo/event card right away.
4. The UI calls `POST /api/v1/conversation/speak` once per sentence and plays each sentence while the next one is synthesised.

Details of each step are in DOCS.md section 4.
