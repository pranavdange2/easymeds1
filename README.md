# Medicine Price Scraper – Backend

## Deploy on Render (no Docker)
1. Create a new **Web Service** from this folder's repo.
2. Runtime: **Python**. Render reads `requirements.txt` and `Procfile`.
3. Start command (already in Procfile): `gunicorn app:app --workers=2 --threads=4 --timeout=120`
4. Health check path: `/health`
5. Add env var (optional): `FRONTEND_ORIGIN` = `https://your-frontend.vercel.app` (or `*` while testing).
6. Deploy. Your API base will look like: `https://<service>.onrender.com`.

## Deploy on Railway/Koyeb (Docker)
1. Use the provided `Dockerfile` in this folder.
2. Set `PORT=8080` for platforms that require it (already set in Dockerfile).
3. Expose port 8080 and deploy.

## Local run
```
python -m venv .venv && . .venv/bin/activate
pip install -r requirements.txt
python app.py
# open http://127.0.0.1:5000/health
```
