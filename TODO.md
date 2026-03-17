# Frontend Deployment for Vercel - Backend on Render ✅

## Steps Status:
- [x] Analyzed project: Frontend Vite+React already uses `VITE_API_URL` env var in src/config.js with localhost:5000 fallback.
- [x] Created TODO.md for tracking.
- [x] Created frontend/.env.example
- [x] Created frontend/vercel.json
- [ ] Set `VITE_API_URL=https://volunteer-coordination-system-v1.onrender.com` in Vercel dashboard.
- [ ] Connect Git repo to Vercel or run `cd Social_Media/frontend && vercel`.
- [ ] Test deployment.

**Summary:** No src code changes needed - already env-var ready! Files added for deployment ease.

**Quick Test Local:**
```bash
cd Social_Media/frontend
cp .env.example .env
npm install
npm run dev
```
Uses localhost:5000 fallback.

**Vercel Deploy:**
1. vercel.com → New Project → Import repo
2. Settings → Environment Variables → Add: VITE_API_URL = https://volunteer-coordination-system-v1.onrender.com
3. Deploy 🚀
