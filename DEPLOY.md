# Deploy (Vercel + Render + Upstash)

## 0) Push code to GitHub
```bash
git init
git add .
git commit -m "init"
gh repo create your-username/whatsapp-bulk --public --source=. --push
```
Or create the repo on GitHub and push manually.

## 1) Upstash Redis
- Create database → copy Redis URL
- Set `REDIS_URL` in Render env to that URL

## 2) Render (Backend)
- Create Web Service from your repo
  - Root directory: `backend`
  - Build: `npm install && npm run build`
  - Start: `npm start`
  - Add environment variables:
    - `WHATSAPP_TOKEN`
    - `WHATSAPP_PHONE_NUMBER_ID`
    - `WABA_ID`
    - `WEBHOOK_VERIFY_TOKEN`
    - `REDIS_URL` (from Upstash)
    - `CORS_ORIGIN` (set later to your Vercel URL)
    - `DEFAULT_REGION=US`, `SEND_CONCURRENCY=8`
- Deploy → copy the backend URL (e.g., https://your-backend.onrender.com)

## 3) Vercel (Frontend)
- Import the repo → select `frontend` folder
- Add env var `VITE_BACKEND_URL` = your Render backend URL
- Deploy → copy frontend URL (e.g., https://your-frontend.vercel.app)

## 4) Update CORS and redeploy backend
- In Render → Settings → Environment → set `CORS_ORIGIN` = your frontend URL
- Redeploy backend

## 5) WhatsApp webhook (optional)
- In Meta Developers → Webhooks → set URL: `https://your-backend.onrender.com/webhooks/whatsapp`
- Verify token = `WEBHOOK_VERIFY_TOKEN`

## 6) Use it
- Visit your frontend URL → upload CSV/XLSX, set template/lang, map columns, configure throttling → Create job → Start.
