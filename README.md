# Oil Spill AI Backend (Team Project)

Backend service for automated processing of satellite images to detect oil spills.  
Built with **FastAPI**, supports **asynchronous processing** via **Celery**, and integrates with an **ML microservice** for image segmentation.  
**Full project:** https://github.com/oil-spill-ai

---

## Competition Result
**Role:** Backend Team Lead  
![](diploma/diploma_en.png)

---

## Architecture

- **FastAPI** — REST API for uploading archives, downloading results, and checking job status.
- **Celery** — background task queue for image processing.
- **Redis** — broker and result backend for Celery.
- **ML microservice** — separate service for image segmentation (see `ml` directory).

---

## Module Overview

### Key Components

- **FastAPI app (`app/main.py`)**  
  REST endpoints for archive upload, job status, and result download.  
  - `POST /api/upload` — accepts a ZIP archive, extracts images, dispatches a Celery job.
  - `GET /api/status/{job_id}` — returns Celery job status.
  - `GET /api/download/{user_hash}` — downloads the results ZIP.
  - `GET /api/archive_time_left/{user_hash}` — shows remaining availability time for the results archive.

- **Celery worker (`app/celery_worker.py`, `app/tasks.py`)**  
  Background processing:
  - `process_archive_task` — calls the ML microservice per image, stores results, builds the final ZIP.
  - Uses Redis as broker and backend.

- **Utilities (`app/utils.py`)**  
  - Save/extract archives, generate unique user identifiers.
  - Send images to the ML service (`send_to_ml_service`), receive and store outputs.
  - Build result archives and schedule automatic cleanup via Celery.

- **Temp cleanup (`app/delete_tasks.py`)**  
  - Automatically deletes result archives and temporary files after a configured TTL (default: 10 minutes).

### Job Lifecycle

1. **Upload** ZIP via `/api/upload`.
2. Archive is saved, images are extracted and normalized.
3. For each image, Celery:
   - sends it to the ML microservice,
   - stores the segmentation result.
4. After processing, a ZIP with results is created.
5. Archive is available at `/api/download/{user_hash}` for a limited time.
6. On TTL expiry, the archive and all temp files are removed automatically.

### Storage

- All temp and final files live under `results/`, one subfolder per user.
- Each archive has a meta file with creation time to track TTL.

### Configuration

- All params (paths, ML URL, Redis config) are set via environment variables or `.env`.
- Defaults: ML at `http://localhost:8002/segment`, Redis at `localhost:6379`.

---

## Quick Start

1) Install dependencies:
```bash
pip install -r requirements.txt
````

2. Run FastAPI:

```bash
uvicorn app.main:app --host 0.0.0.0 --port 8000
```

3. Start Celery worker (ensure Redis is running):

```bash
celery -A app worker --loglevel=info
```

4. (Optional) Start Redis via Docker:

```bash
docker run --name redis-container -p 6379:6379 -d redis
```

---

## API

* `POST /api/upload` — upload ZIP with images, returns `job_id` and `user_hash`
* `GET /api/status/{job_id}` — check job status
* `GET /api/download/{user_hash}` — download results ZIP
* `GET /api/archive_time_left/{user_hash}` — remaining lifetime (seconds) of the archive

---

## Project Structure

```
backend/
├── app/
│   ├── main.py           # FastAPI app and endpoints
│   ├── celery_worker.py  # Celery initialization
│   ├── tasks.py          # Celery tasks for archive processing
│   ├── utils.py          # Helpers; ML service integration
│   ├── delete_tasks.py   # Scheduled cleanup tasks
├── requirements.txt      # Python dependencies
├── Dockerfile            # Optional Docker image
├── .env                  # Optional env file
└── README.md             # This document
```

---

## Dependencies

* fastapi
* uvicorn
* celery[redis]
* redis
* requests
* aiofiles
* python-multipart
* python-dotenv
* httpx

Install all:

```bash
pip install -r requirements.txt
```

---

## Notes

* Requires a running ML microservice (see `ml` directory).
* Configure CORS and environment variables via `.env`.
* Temp and result files are stored in `results/`.
* For details, see the source code or contact the maintainer.

