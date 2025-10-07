# Auto Folder Web App — Render Deploy

## Build
```
pip install -r requirements.txt
```

## Run (Render)
```
gunicorn app:app --bind 0.0.0.0:$PORT --timeout 120
```

## Health check
- Path: `/healthz` returns `200 ok`

## iFrame embed
The app sets headers to allow embedding from `https://kaeruhakaeru.com`:
- `Content-Security-Policy: frame-ancestors https://kaeruhakaeru.com https://*.kaeruhakaeru.com`
- `X-Frame-Options: ALLOW-FROM https://kaeruhakaeru.com` (legacy/optional)

Adjust these if your blog domain differs.
