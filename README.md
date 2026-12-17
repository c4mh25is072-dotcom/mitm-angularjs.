# QUANTRO AI — Full-stack engineering drawing inspection

A runnable authenticated web application with:
- Email/password registration and login (JWT)
- Per-user inspection history
- PDF, JPG/PNG and DXF uploads
- Server-side PDF rasterization, OpenCV preprocessing, Tesseract OCR and DXF entity inspection
- Rule-based findings and annotated first-page image output
- Optional hook for a separately trained YOLO detector

## Important capability boundary

This project performs genuine automated inspection using OCR, computer vision and CAD entity/rule checks. It is **not** a universally trained engineering-drawing model and cannot reliably infer every design intent, missing dimension, tolerance violation, or standards compliance from an arbitrary drawing. The current checks intentionally report *suspected issues for human review*. No model weights or labelled training dataset are bundled; a learned detector needs your own annotated dataset and validation.

## Run locally (Docker recommended)

1. Install Docker Desktop.
2. Copy `.env.example` to `.env`; set `SECRET_KEY` to a long random value.
3. Run:

   ```bash
   docker compose up --build
   ```

4. Open http://localhost:8000 and create an account.

Docker installs Tesseract. The Python environment includes OpenCV, PyMuPDF and ezdxf. SQLite stores users and inspection metadata in `./data/quantro.db`.

## Run without Docker

Install system Tesseract OCR first (for Ubuntu: `sudo apt-get install tesseract-ocr`), then:

```bash
python -m venv .venv
source .venv/bin/activate        # Windows: .venv\\Scripts\\activate
pip install -r requirements.txt
mkdir -p data/uploads data/reports
uvicorn app.main:app --reload
```

Open http://127.0.0.1:8000.

## API

- `POST /api/register` JSON `{ "email": "...", "password": "at-least-8-chars" }`
- `POST /api/login` same JSON; returns bearer token
- `GET /api/me` authenticated
- `POST /api/inspect` authenticated multipart field `file`
- `GET /api/inspections` authenticated history
- `GET /api/inspections/{id}` authenticated report
- `GET /api/inspections/{id}/annotated` authenticated annotated raster image
- `GET /api/health`

Swagger docs: http://localhost:8000/docs

## Add a trained detector

1. Collect representative drawings with permission.
2. Label target classes (e.g. dimension text, tolerance callout, symbol, leader, title block, known defect categories) using a consistent annotation policy.
3. Split by source/project—not random near-duplicate pages—into train/validation/test.
4. Train a detector such as YOLO with Ultralytics in a separate training environment; evaluate per-class precision, recall, mAP and false-positive rates.
5. Deploy the resulting `best.pt` file securely and install `ultralytics` in the app environment.
6. Set `QUANTRO_YOLO_WEIGHTS=/absolute/path/to/best.pt` and restart.

The optional YOLO hook returns model detections as review findings. A generic object detector only detects the classes it was trained to recognize; it does not automatically know whether a dimension is engineering-correct. Add a validated engineering rule engine and/or a task-specific model for each error class.

## Production hardening required before public launch

This repository is a functional starter implementation, not a production security certification. Before exposing it to the public internet:
- Use PostgreSQL, HTTPS, secure secrets, rate limiting, email verification, password reset and stronger session controls.
- Add malware scanning, file type/content validation, per-user quotas, upload throttling, retention/deletion controls and backups.
- Store uploads in private object storage; use background workers for large PDFs and model inference.
- Add audit logs, monitoring, structured error handling and automated tests.
- Review privacy, consent, licensing and applicable engineering standards.
- Validate every detector against a held-out dataset and have qualified engineers approve the rules.

## Current limitations

- PDF raster analysis is limited to the first page for the annotated preview, while OCR checks process up to 10 pages.
- Raster image annotations mark OCR/rule finding boxes only; broad geometry warnings may have no coordinate.
- DXF analysis reads model-space entities and checks native DIMENSION entities/repeated dimension labels. It does not interpret every block, paper-space layout, external reference or proprietary DWG.
- No automated correction is applied. Findings are prompts for a qualified reviewer.
