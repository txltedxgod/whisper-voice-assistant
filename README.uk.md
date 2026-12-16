# whisper-voice-assistant

[English](README.md) · [Українська](README.uk.md)

Аналізатор телеметрії PCM WAV (RMS/VAD через `analyze_wav_bytes`) та regex-інтерпретатор текстових команд (`interpret_command`) на **FastAPI** (`voice/api.py`).

---

## Швидкий старт

```bash
pip install -r requirements.txt
uvicorn voice.api:app --host 0.0.0.0 --port 8000
```

### Docker Compose

```bash
docker compose up --build
```

## Тестування та лінтинг

```bash
pip install -r requirements.txt pytest ruff httpx
ruff check .
pytest -v tests/
```

## Ліцензія

[MIT](LICENSE)
