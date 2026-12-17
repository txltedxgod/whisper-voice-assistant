# whisper-voice-assistant

[English](README.md) · [Українська](README.uk.md)

[![CI](https://github.com/txltedxgod/whisper-voice-assistant/actions/workflows/ci.yml/badge.svg)](https://github.com/txltedxgod/whisper-voice-assistant/actions/workflows/ci.yml)
![License: MIT](https://img.shields.io/badge/License-MIT-3DA639.svg)

Аналізатор телеметрії PCM WAV (RMS/VAD через `analyze_wav_bytes`) та regex-інтерпретатор текстових команд (`interpret_command`) на **FastAPI** (`voice/api.py`).

## Ключові особливості

- **Чітка структура на Python** — основні компоненти зосереджені в `.ruff_cache/ (0.17.5, CACHEDIR.TAG)`.
- **Автоматична перевірка** — локальні тести та GitHub Actions CI.
- **HTTP API** — надає `3` маршрутів, зокрема `GET /health`.

---

## Архітектура

```mermaid
flowchart LR
    CLI[Клієнт / HTTP] --> API[FastAPI / Точка входу]
    API --> SVC[Основна логіка та сховище]
```

## Структура проєкту

```text
.ruff_cache/ (0.17.5, CACHEDIR.TAG)
Dockerfile
docker-compose.yml
pyproject.toml
requirements.txt
tests/ (test_voice.py)
voice/ (__init__.py, api.py, pipeline.py)
```

## Швидкий старт

```bash
pip install -r requirements.txt
uvicorn voice.api:app --host 0.0.0.0 --port 8000
```

### Docker Compose

```bash
docker compose up --build
```

## Ендпоїнти API

- `GET /health`
- `POST /api/v1/voice/turn`
- `POST /api/v1/voice/analyze-audio`

## Тестування

```bash
ruff check .
pytest -v tests/
```

## Ліцензія

[MIT](LICENSE)
