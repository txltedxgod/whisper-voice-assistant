# whisper-voice-assistant

[English](README.md) · [Українська](README.uk.md)

[![CI](https://github.com/txltedxgod/whisper-voice-assistant/actions/workflows/ci.yml/badge.svg)](https://github.com/txltedxgod/whisper-voice-assistant/actions/workflows/ci.yml)
![License: MIT](https://img.shields.io/badge/License-MIT-3DA639.svg)

Pure-Python PCM WAV RMS/VAD telemetry analyzer (`analyze_wav_bytes`) and regex/keyword NLU command interpreter (`interpret_command`) exposed via **FastAPI** (`voice/api.py`).

## Highlights

- **Focused Python codebase** — structured around `.ruff_cache/ (0.17.5, CACHEDIR.TAG)`.
- **Automated verification** — includes local checks and GitHub Actions CI.
- **HTTP API** — exposes `3` documented route(s) including `GET /health`.

---

## Architecture

```mermaid
flowchart LR
    CLI[Client / HTTP] --> API[FastAPI / App Entrypoint]
    API --> SVC[Core Logic & Storage]
```

## Project layout

```text
.ruff_cache/ (0.17.5, CACHEDIR.TAG)
Dockerfile
docker-compose.yml
pyproject.toml
requirements.txt
tests/ (test_voice.py)
voice/ (__init__.py, api.py, pipeline.py)
```

## Quick start

```bash
pip install -r requirements.txt
uvicorn voice.api:app --host 0.0.0.0 --port 8000
```

### Docker Compose

```bash
docker compose up --build
```

## API endpoints

- `GET /health`
- `POST /api/v1/voice/turn`
- `POST /api/v1/voice/analyze-audio`

## Testing

```bash
ruff check .
pytest -v tests/
```

## License

[MIT](LICENSE)
