# Smart School (مدرستي الذكية + مهارة)

Deployed on Render as a Node web service: https://smart-school-web-9g8k.onrender.com

The application source is packed as `source.tar.gz`, committed here as base64
text in `part.aa` .. `part.ad`. The build command rebuilds and unpacks it:

```
cat part.aa part.ab part.ac part.ad > source.b64
base64 -d source.b64 > source.tar.gz
tar xzf source.tar.gz && npm install && node scripts/seed-demo.js
```

Start command: `npm start` (school site, admin dashboard, Mehara at `/mehara/`).

Environment variables (Render dashboard only, never committed):
- `GROQ_API_KEY` — the AI key.
- `GROQ_MODEL` and `AGENT_MODEL` = `openai/gpt-oss-120b`.
- `ADMIN_EMAIL` / `ADMIN_PASSWORD` — the manager account. It is created at boot
  and re-flagged as admin on every start; anonymous self-registration is refused,
  so a visitor can never claim the manager slot. The same pair is used by Mehara.
- `NODE_VERSION` = 22.

Demo build: the free Render plan has no persistent disk, so the SQLite database is
recreated from the demo seed on every restart and anything entered in the dashboard
is lost. The home page says so. Do not use it as a real school system as it stands.
