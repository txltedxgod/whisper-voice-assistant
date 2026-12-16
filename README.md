# whisper-voice-assistant

[English](README.md) · [Українська](README.uk.md)

Pure-Python PCM WAV RMS/VAD telemetry analyzer (`analyze_wav_bytes`) and regex/keyword NLU command interpreter (`interpret_command`) exposed via **FastAPI** (`voice/api.py`).

---

## Quick Start

```bash
pip install -r requirements.txt
uvicorn voice.api:app --host 0.0.0.0 --port 8000
```

### Docker Compose

```bash
docker compose up --build
```

## Testing & Linting

```bash
pip install -r requirements.txt pytest ruff httpx
ruff check .
pytest -v tests/
```

## License

[MIT](LICENSE)
