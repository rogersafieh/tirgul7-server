# tirgul7-server

Small FastAPI notes API for Tutorial 7. It keeps notes in memory and exposes endpoints to list, read, add, and delete them. This is the backend for the notes app at [rogersafieh/tirgul7-notes-app](https://github.com/rogersafieh/tirgul7-notes-app).

**Rojeh Safieh** — final-year Software Engineering student, cybersecurity track, Kinneret Academic College.

## Stack

- Python 3.9 or newer (`list[Note]` hints in `main.py`)
- FastAPI, with Pydantic models for the request and response bodies
- Uvicorn
- FastAPI `CORSMiddleware`

`requirements.txt` lists `fastapi` and `uvicorn` with no version pins. The OpenAPI app metadata is title `שרת הפתקים`, description `שרת לתרגול 7. מחזיק פתקים בזיכרון. כאן אפשר לנסות כל נקודת קצה.`, version `1.0.0`.

## What it stores

A note has an integer `id` and a string `text`. On startup the process holds two notes, and the next id is `3`:

| id | text |
| -- | ---- |
| 1 | לקנות חלב |
| 2 | ללמוד לבוחן |

New notes take the next integer id. Deleted ids are not reused. The list and the counter are module globals (`notes`, `next_id`).

## Endpoints

| Method | Path | Success | Error |
| --- | --- | --- | --- |
| `GET` | `/` | `200` `{"message": "השרת עובד!"}` | |
| `GET` | `/notes` | `200` JSON array of `{id, text}` | |
| `GET` | `/notes/{note_id}` | `200` one note | `404` `{"detail": "אין פתק כזה"}` |
| `POST` | `/notes` | `201` the created note | `400` `{"detail": "פתק ריק"}` when `text` is empty after `strip()` |
| `DELETE` | `/notes/{note_id}` | `200` `{"message": "הפתק נמחק"}` | `404` `{"detail": "אין פתק כזה"}` |

`POST /notes` expects `{"text": "..."}`. Leading and trailing whitespace is removed before the note is stored.

Swagger UI groups `/` under `בדיקה` and the note routes under `פתקים`: [http://127.0.0.1:8000/docs](http://127.0.0.1:8000/docs)

## How to run

`run.py` creates a virtual environment if it is missing, installs `requirements.txt` into it, and starts Uvicorn.

```bash
python3 run.py
```

On Windows:

```bash
py run.py
```

The environment lives outside this folder, at `~/.venvs/tirgul7`. Later runs reuse it. Uvicorn is started as `main:app` with `--reload` on port `8000`.

- Default bind address: `127.0.0.1`
- On WSL, or when you pass `--phone`, the bind address is `0.0.0.0`

Startup prints the Swagger URL `http://127.0.0.1:8000/docs`. Stop the server with Ctrl+C.

If creating the virtual environment fails on Ubuntu or WSL:

```bash
sudo apt install -y python3-venv
python3 run.py
```

## Limitations

- **In-memory store.** Notes exist only in the server process. A restart, or a reload from `--reload`, discards notes added at runtime and restores the two seed notes. Nothing is written to disk, and the list is not shared across processes.
- **Open CORS.** `CORSMiddleware` sets `allow_origins`, `allow_methods`, and `allow_headers` to `["*"]`. Any origin can call the API from a browser. `allow_credentials` is left at the framework default (`False`).

The routes do not check who is calling.

## Possible improvements

- Persist notes so they survive a restart.
- Allow only the notes app origin in CORS instead of `*`.
- Pin `fastapi` and `uvicorn` in `requirements.txt`.
- Add tests for listing, creating, rejecting an empty note, and the `404` responses.
