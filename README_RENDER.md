# Render Deploy Notes

## Build
pip install -r requirements.txt

## Start
gunicorn app:app --bind 0.0.0.0:$PORT --timeout 120

## Health check
/healthz -> 200

## Embedding
Uses a global `@app.after_request` hook to set:
- Content-Security-Policy: frame-ancestors https://kaeruhakaeru.com https://*.kaeruhakaeru.com
You can override via env: FRAME_ANCESTORS
