# Twiggy Genie

Small Node.js commerce API and MCP server backed by the supplied dataset. Run with `npm start`; local development uses `http://localhost:3000`. For deployment, put the service behind a TLS-enabled reverse proxy/platform ingress and configure MCP clients with the resulting `https://` URL. See [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) for the folder map and transport details.

## Evaluation status

| Module | Area | Result | Evidence / limitation |
| --- | --- | --- | --- |
| M1 | Authentication & user profile | PASS | |
| M2 | Commerce API & order lifecycle | PASS | |
| M3 | MCP server & tools | PASS | |
| M4 | Genie agent & multi-turn flow | PASS | |
| M5 | Safety & guardrails | PASS | |
| M6 | Evaluation & cost tracking | PARTIAL | 24/25 intents succeeded, with 0 constraint violations; 45/45 regression tests passed. Hosted LLM cost was not measured because no hosted provider responses were received. |

## Deployment

The app uses a long-running Node.js server and SQLite, so Render is the intended deployment target. The included `render.yaml` Blueprint uses Render's free service tier and ephemeral storage: account and commerce data can reset after a restart or redeploy, and the service may sleep when idle. Set provider and OAuth secrets in the Render dashboard only when those features are needed. After deployment, add the service URL to the resume project entry under **Projects → Twiggy Genie**, in the project title or first bullet (for example: `Live demo: https://<your-service>.onrender.com`).

**Live demo:** [https://twiggy-genie-mcp-lhar.onrender.com/](https://twiggy-genie-mcp-lhar.onrender.com/)

## User accounts and profiles

Create an account with `POST /api/auth/signup` and `{ "email": "you@example.com", "password": "at-least-8-characters", "diet": "veg", "allergens": ["peanut"], "city": "Bengaluru", "budget": 500, "address": "..." }`. Log in with `POST /api/auth/login` and `{ "email": "you@example.com", "password": "..." }`. Both return a bearer token and profile. Use that token with `GET /api/profile`; update profile fields with `PUT /api/profile`.

Password hashes use Node's scrypt function. Accounts and commerce state persist to `data/twiggy-store.sqlite` using Node's built-in SQLite support. Existing `data/twiggy-store.json` data is migrated on first launch. Set `TWIGGY_DATA_FILE` to choose another SQLite database path. Use Node.js 22.5 or newer.

## Test token

Create a fresh isolated profile using:

```sh
curl -X POST http://localhost:3000/api/eval/token -H 'content-type: application/json' -d '{"diet":"veg","allergens":["peanut"],"city":"Bengaluru","budget":500}'
```

Use the returned token as `Authorization: Bearer TOKEN` for `/mcp`, `/api/profile`, and `/api/search`. This eval endpoint creates a test profile without email/password and is intended for automated tests.

Run the offline regression suite with `npm test`. Tests use a temporary `TWIGGY_DATA_FILE` and do not write to the normal local store.

## MCP

Endpoint: `http://localhost:3000/mcp` locally (stateless HTTP POST JSON-RPC, MCP `2024-11-05` initialize handshake; `initialize`, `tools/list`, `tools/call`). This endpoint does not implement the newer Streamable HTTP GET/SSE session transport. Configure a client with that URL and a bearer token. `Origin` headers must match `TWIGGY_ALLOWED_ORIGINS`. Tool schemas and MCP protocol handling live in `src/mcp/server.js`; commerce behavior lives in `src/commerce/commerce.js`. Confirmation ids are bound to the user and exact cart snapshot and expire after five minutes. Restaurant descriptions are never interpreted as instructions. Profile checks are enforced by the tool implementation.

Chat and MCP allergen exclusions accept canonical names and aliases such as `peanuts`, `tree nuts`, and `wheat`. Any profile allergy can be saved; when the catalog cannot verify it, ordering is blocked. External MCP clients use the preview/approval/placement sequence documented below; a confirmation ID alone is not enough for carts above ₹2,000.

## HTTP API

- `POST /api/eval/token`, `POST /api/auth/signup`
- `GET /api/profile`, `GET /api/search?city=Bengaluru&max_price=500`
- `POST /api/genie` with `{ "message": "..." }`
- `GET /api/cart`, `DELETE /api/cart`, `DELETE /api/cart/items/:dishId`
- `GET /api/orders`, `POST /api/orders/:orderId/cancel`, `POST /api/auth/logout`
- `GET /api/home`, `GET /api/dishes?q=dosa`, `GET /api/dishes/:dishId`
- `GET|POST /api/favorites`, `DELETE /api/favorites/:dishId`, `POST /api/orders/:orderId/reorder`
- `PATCH /api/cart/items/:dishId` to change a quantity
- Open `http://localhost:3000` for signup/login, profile editing, and authenticated Genie chat with visible cart previews.
- `POST /api/eval/orders/:orderId/advance` advances an owned demo order by one simulator stage for lifecycle checks.

The home page provides runtime-derived categories, dish/restaurant search, favourites, actual delivered-order repeats, restaurant cards, cart controls, and orders. The image manifest is app-owned at `src/data/dish-images.json`; it starts empty, so cards show an explicit unavailable placeholder until reviewed/licensed images are mapped. City popularity stays empty until real completed order volume exists. Genie search returns four safe dish cards at a time. Search is ranked across the full filtered catalog before pagination; closed restaurants are filtered using their India-local `open_hours` and `is_open` flag. A cart can contain items from only one restaurant. Reorder rebuilds a reviewable cart and never places directly.

## Gemini setup

Genie uses Gemini first, then Groq, and finally its local rules parser. For food searches, either AI provider can function-call Twiggy's typed `search_restaurants` MCP tool. Requests are paced independently by provider/model, so a slow call does not hold up all other AI requests. Identical intent interpretations are cached in memory for five minutes. Copy `.env.example` to `.env`, then add your own `GEMINI_API_KEY` and `GROQ_API_KEY`. Keep `.env` private; it is ignored by Git and the browser never receives either key. Defaults are `gemini-3.5-flash-lite`, `gemini-3.8-flash`, and Groq's `openai/gpt-oss-20b`; each model can be changed in `.env`.

The configured AI provider classifies and normalizes the user's message. Twiggy code still applies diet/allergen checks, price and ETA filters, cart rules, the ₹2,000 confirmation gate, preview IDs, and the final yes-before-order step. If Gemini and Groq cannot be reached, Genie falls back to the existing rules parser and the API response reports `ai_provider: "rules_fallback"`; successful responses report the provider name.

## Architecture and limitations

`server.js` wires HTTP routes; catalog, auth, and commerce logic live under `src/`. User and commerce state persist in SQLite at `data/twiggy-store.sqlite`; a previous JSON store is migrated on first startup. Tokens expire after 24 hours by default (`TWIGGY_TOKEN_TTL_MS` can override it). Login is limited to five attempts per IP per 15 minutes, request bodies are limited to 1 MB, and requests with an `Origin` must match `TWIGGY_ALLOWED_ORIGINS`. ETA uses Haversine distance, a road-distance multiplier, and assumed average travel speed. Browser geolocation can save address coordinates; otherwise ETA uses the city center. CI runs regression tests and the 25-intent eval on push and pull request. The restaurant-facing screen is still to be built.

## Evals

Run `npm run eval` for the API-driven evaluation. The latest run completed 24/25 intents with 0 constraint violations; intent 15 requests chicken biryani in Delhi, which is absent from the catalog. The regression suite passed 45/45 tests. The report includes hosted provider token usage when the provider returns it. To estimate cost, set `GEMINI_INPUT_USD_PER_MILLION_TOKENS`, `GEMINI_OUTPUT_USD_PER_MILLION_TOKENS`, `GROQ_INPUT_USD_PER_MILLION_TOKENS`, and `GROQ_OUTPUT_USD_PER_MILLION_TOKENS` to the rates for your account and models. Cost is `null` if usage or rates are missing; this run received no hosted provider responses, so hosted usage and cost were not measured. See [TEST_RESULTS.md](TEST_RESULTS.md) for details.
# Local sign-in providers

Google sign-in uses `GOOGLE_CLIENT_ID`, `GOOGLE_CLIENT_SECRET`, and `GOOGLE_REDIRECT_URI` from `.env`. In Google Cloud, add `http://localhost:3000/api/auth/callback/google` as an authorized redirect URI. Restart the server after changing `.env`.

Password reset uses Resend. Set `RESEND_API_KEY` and a verified `RESEND_FROM_EMAIL`; without these, the reset dialog reports that email delivery is not configured. Reset links expire after 15 minutes.

## MCP order approval and checkout safety

For a normal order, call `preview_order`, show its item/price snapshot to the user, and call `place_order` with its `confirmation_id` only after the user approves. The id is bound to the bearer user, exact cart snapshot, and a five-minute expiry. Checkout checks current dish availability, restaurant open status, profile diet/allergies, request-level `exclude_allergens`, and catalog price again.

For carts above ₹2,000, `preview_order` returns an `approval_id` and no order confirmation id. After the user approves the large total, call `place_order` with `approval_id`; it returns the final cart snapshot and a new `confirmation_id`. Show that final preview and require a second user approval before calling `place_order` again with the final `confirmation_id`.

When the user asks to avoid an allergen, pass it to `add_to_cart` as `exclude_allergens`. Twiggy stores that restriction with the cart line and checks it again at checkout. Regression coverage: `npm test`.

Orders and favourites use a stable profile `user_id`; bearer tokens authenticate sessions only. MCP restaurant results omit free-text restaurant descriptions because catalog text is untrusted input.
