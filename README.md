# Taxmann PDF Watermark Tool

A Flask application that adds a centered, semi-transparent Taxmann logo watermark to every page of an uploaded PDF. The watermark is fixed at 12% opacity, 100% size, and 45 degrees diagonal rotation. The original PDF is never overwritten, and the generated file is kept temporarily for preview and download.

## Requirements

- Python 3.10 or newer
- pip

## Run locally

From this directory:

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -r requirements.txt
python app.py
```

Open [http://127.0.0.1:5000](http://127.0.0.1:5000).

The app accepts PDFs up to 50 MB. Generated PDFs are stored in the system temporary directory under `taxmann-pdf-watermark` and files older than two hours are removed when a new processing request starts.

## Notes

- Text, images, vector graphics, page dimensions, and page quality are preserved by placing the watermark as an additional PDF image layer.
- After processing, the generated PDF opens in a new browser tab. The embedded viewer also remains available in the app result state.
- The logo asset is `static/taxmann_logo.png`.

## Deploy with GitHub and Render

1. Push this folder to a GitHub repository.
2. In Render, create a **New Web Service** and connect the repository.
3. Use:
   - Build command: `pip install -r requirements.txt`
   - Start command: `gunicorn app:app`
4. Deploy and share the Render URL.

Render supplies the `PORT` environment variable automatically. The application listens on that port and on all network interfaces in production.
