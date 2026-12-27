# Architecture map

The app is organized by responsibility so the backend can be expanded without keeping every feature in one file.

## Transport

The Node process serves plain HTTP locally at `http://localhost:3000`. In production, Render terminates TLS and forwards requests to the Node service. The public app URL is [https://twiggy-genie-mcp-lhar.onrender.com](https://twiggy-genie-mcp-lhar.onrender.com)
Requests with an `Origin` header are checked against the comma-separated `TWIGGY_ALLOWED_ORIGINS` allowlist. Set the exact deployed app origin, `https://twiggy-genie-d2xd.onrender.com`, in Render. Add any MCP Inspector origin only when that client needs browser access. The Google OAuth redirect must be `https://twiggy-genie-d2xd.onrender.com/api/auth/callback/google` in both Render's `GOOGLE_REDIRECT_URI` and the OAuth client's authorized redirect URI list. Set `TWIGGY_PUBLIC_URL` to the public app URL so password reset emails link back to the deployed app.

## Production deployment

The service runs on Render's free web service tier. It can sleep while idle, so the first request after inactivity may take longer. SQLite uses an ephemeral service filesystem in this configuration; account, session, cart, and order data can be lost when the service restarts or redeploys. Use persistent storage or an external database before relying on production data across restarts.

Keep API keys and OAuth secrets in Render environment variables. Do not add them to the repository or browser code. The home page and API share one origin, so browser requests use the Render URL above.

```text
DATASET/              Supplied restaurants, dishes, and sample intents
src/
  server.js           HTTP entry point and route wiring (current implementation)
  auth/auth.js        Token creation, bearer parsing, and profile normalization
  commerce/commerce.js Catalog search, menus, cart, confirmation, and order lifecycle
  mcp/server.js       MCP JSON-RPC handling and typed tool schemas
  agent/genie.js      Genie conversation and two-step confirmation flow
  data/catalog.js     Loads the supplied JSON catalog and builds ID indexes
  data/persistence.js SQLite persistence, transactional state updates, and JSON migration
scripts/
  eval.js             Dataset-driven evaluation command
docs/
  ARCHITECTURE.md     This project map
```

HTTP routes are wired in `src/server.js`; catalog loading lives in `src/data/catalog.js`, profile/token handling lives in `src/auth/auth.js`, commerce operations live in `src/commerce/commerce.js`, MCP protocol/tool handling lives in `src/mcp/server.js`, and Genie conversation logic lives in `src/agent/genie.js`. The browser chat is served from `public/index.html`.

SQLite persists users, accounts, sessions, carts, orders, confirmations, and favourites. Orders and favourites use stable profile `user_id` values; bearer tokens authenticate individual sessions. MCP restaurant responses omit free-text descriptions because catalog text is untrusted input.
