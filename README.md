# Smart School (مدرستي الذكية + مهارة)

Deployed on Render as a Node web service.

The application source is packed as `source.tar.gz`, committed here as base64
text in `part.aa` .. `part.ad`. The build command rebuilds and unpacks it:

```
cat part.aa part.ab part.ac part.ad > source.b64
base64 -d source.b64 > source.tar.gz
tar xzf source.tar.gz && npm install && node scripts/seed-demo.js
```

Start command: `npm start` (school site, admin dashboard, Mehara at `/mehara/`).

Environment variables: `GROQ_API_KEY` (set in the Render dashboard, never committed),
`GROQ_MODEL` and `AGENT_MODEL` = `openai/gpt-oss-120b`, `NODE_VERSION` = 22.

The free Render plan has no persistent disk: the SQLite database is recreated from
the demo seed on every restart, so data added through the admin dashboard does not
survive a restart.
