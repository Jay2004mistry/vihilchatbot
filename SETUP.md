# Vihil chatbot (Groq API key)

The website widget calls this FastAPI app (`app.py`, port **8000**). Live answers use **Groq** (`GROQ_API_KEY`). If the key expires, chat falls back to offline mode or errors.

## 1. New Groq key

1. Open [Groq Console → API Keys](https://console.groq.com/keys)
2. **Create API Key**, copy it (starts with `gsk_`)
3. **Do not** paste keys in chat or commit them to Git

## 2. Local setup

```bash
cd vihilchatbot
cp .env.example .env
# Edit .env → set GROQ_API_KEY=gsk_...
pip install -r requirements.txt
python app.py
```

Test: http://127.0.0.1:8000 — widget on http://localhost:3000 uses this by default.

## 3. Vihil Web (local)

In `Vihil_Web/.env.local` (optional if chatbot is on 8000):

```
NEXT_PUBLIC_CHATBOT_API_URL=http://127.0.0.1:8000
```

Restart `npm run dev` after changing env.

## 4. Production (live site) — chatbot on www.vihilinfotech.com

Live website **cannot** use `localhost:8000`. You need a public URL for this API.

### A) Deploy on Render (recommended)

1. Push `vihilchatbot` to GitHub (repo already exists if you use `origin`).
2. [Render](https://render.com) → **New** → **Blueprint** (or **Web Service**).
3. Connect the **vihilchatbot** repo.
4. If not using `render.yaml`, set:
   - **Build:** `pip install -r requirements.txt`
   - **Start:** `uvicorn app:app --host 0.0.0.0 --port $PORT`
5. **Environment** → add **`GROQ_API_KEY`** = your `gsk_...` key (same as local `.env`).
6. Deploy → copy the URL, e.g. `https://vihil-chatbot.onrender.com` (no trailing `/`).

### B) Connect Vihil website (Vercel)

1. [Vercel](https://vercel.com) → project **vihil-web** → **Settings** → **Environment Variables**.
2. Add:
   - **Key:** `NEXT_PUBLIC_CHATBOT_API_URL`
   - **Value:** `https://YOUR-RENDER-URL` (from step A6)
   - **Environment:** Production (and Preview if you want)
3. **Deployments** → **Redeploy** production.

### C) Test live

```bash
curl -X POST "https://YOUR-RENDER-URL/api/query" \
  -H "Content-Type: application/json" \
  -d '{"query":"What services does Vihil offer?"}'
```

Then open https://www.vihilinfotech.com → orange chat bubble → ask a question.

**Note:** Render free tier sleeps after idle; first message may take ~30s to wake.

## CLI alternative (terminal)

```bash
cd vihilchatbot
python qa_engine.py
# then: /setkey gsk_your_new_key
```

This writes `GROQ_API_KEY` to `.env`.