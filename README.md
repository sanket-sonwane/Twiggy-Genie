# Twiggy Genie

**A food-ordering assistant you can talk to—or connect to any MCP client.**

Twiggy Genie turns a natural-language request into a checked cart and an order preview. It searches a seeded catalog of 120 restaurants and 3,000 dishes, applies the user's diet and allergy profile, and waits for explicit approval before Genie places an order.

This is a demonstration system: the restaurant catalog is sample data, and delivery and order tracking are simulated. It does not send orders to real restaurants or couriers.

| | |
|---|---|
| Web app | [twiggy-genie-gules-mu.vercel.app](https://twiggy-genie-gules-mu.vercel.app) |
| API and interactive docs | [API](https://twiggy-genie-l8mg.onrender.com) · [/docs](https://twiggy-genie-l8mg.onrender.com/docs) · [/health](https://twiggy-genie-l8mg.onrender.com/health) |
| MCP endpoint | `https://twiggy-genie-l8mg.onrender.com/mcp` |
| System design | [ARCHITECTURE.md](ARCHITECTURE.md) |
| Evaluation details | [backend/evals/RESULTS.md](backend/evals/RESULTS.md) |

The hosted API uses a free tier and may take a little time to wake after being idle.

## Why Twiggy Genie

The same commerce rules power the web app, REST API, and MCP tools. The model can suggest and coordinate actions, but important ordering rules are enforced by the backend—not left to prompt instructions.

```mermaid
flowchart LR
  B["Next.js web app"] -->|"REST + SSE"| API["FastAPI"]
  B -->|"chat stream"| G["Genie agent"]
  G <-->|"Gemini"| L["Gemini API"]
  G -->|"MCP tools"| M["MCP server"]
  C["External MCP client"] -->|"Bearer token"| M
  API --> S["Shared commerce and order logic"]
  M --> S
  S --> DB[("SQLite locally<br/>Postgres when deployed")]
```

An order follows a deliberate preview-and-confirm flow:

1. Genie searches menus and builds a cart from one restaurant.
2. The server checks the cart and creates a short-lived preview.
3. Genie shows the items, total, delivery estimate, and address, then waits.
4. Only after the user approves that preview can Genie place the order.
5. The app tracks the simulated order through its delivery stages.

## What it can do

- Search restaurants and dishes by request, city, cuisine, price, rating, spice, and delivery estimate.
- Create a profile with a diet, allergens, city, address, and budget; edit it later.
- Manage a single-restaurant cart, preview an order, place it with approval, track it, or cancel it before it goes out for delivery.
- Stream Genie's response and show its tool-call trace in the web app.
- Rebuild conversation history after reload and derive preference suggestions from past orders.
- Use time and optional Open-Meteo weather data to shape suggestions. These are hints, not ordering instructions.
- Use browser speech input and optional read-aloud where the browser supports the Web Speech API.
- Connect through MCP using the same authenticated commerce tools as the web app.

![Genie chat with its tool trace and dish suggestions](docs/screenshot-chat-dark.png)

## Safety and order rules

- Diet and allergen checks run during search, cart updates, order preview, and order placement.
- A cart can contain items from only one restaurant; closed restaurants cannot accept orders.
- A preview confirmation is tied to the user and exact cart, expires after 10 minutes, and can be used once. The server rechecks the cart before placement.
- Genie must receive a clear approval in a later message after showing the preview. A cart change requires a new preview and approval.
- For Genie orders above ₹2,000, Genie asks for a separate confirmation of the amount.
- When the user states a spending limit, Genie passes it to the server for validation. The profile budget is also shown in the cart.
- Instruction-like text in restaurant descriptions is filtered, and tool results are treated as data rather than instructions.

The high-value confirmation has an important limitation for external MCP clients: the server accepts a `confirm_high_value` tool argument, so a client can set it directly. Genie applies the additional conversational confirmation gate, but that gate does not govern other MCP clients.

## Try it

### In the browser

Open the [web app](https://twiggy-genie-gules-mu.vercel.app), choose **Quick start**, set a profile, and ask for a meal—for example:

> Find something spicy under ₹300 that can arrive in 30 minutes.

Quick start creates a fresh demo user; no account is needed. Genie will show an order preview and wait for your approval before placing it.

### From an MCP client

First request a bearer token for a demo profile:

```bash
curl -X POST http://127.0.0.1:8000/api/eval/token \
  -H "Content-Type: application/json" \
  -d '{"diet":"veg","allergens":["peanut"],"city":"Bengaluru","budget":500}'
```

Use the returned token as `Authorization: Bearer <token>` when connecting to `/mcp`. For example, with `mcp-remote`:

```json
{
  "mcpServers": {
    "twiggy": {
      "command": "npx",
      "args": [
        "mcp-remote",
        "http://127.0.0.1:8000/mcp",
        "--header",
        "Authorization: Bearer <token>"
      ]
    }
  }
}
```

For the hosted MCP endpoint, replace the local API URL with `https://twiggy-genie-l8mg.onrender.com`. Treat the token as a credential; do not commit or share it.

The `/api/eval/token` endpoint is intentionally unauthenticated for demos and evaluations. It creates a new user and should not be exposed in a production service without abuse controls.

### MCP tools

The Streamable HTTP MCP server exposes 11 tools:

| Tool | Purpose |
|---|---|
| `get_profile` | Read the authenticated user's ordering profile |
| `search_restaurants`, `get_menu` | Find restaurants and inspect dishes |
| `add_to_cart`, `update_cart_item`, `clear_cart`, `view_cart` | Manage the user's cart |
| `preview_order`, `place_order` | Validate a cart, then place it with a confirmation ID |
| `track_order`, `cancel_order` | Track or cancel an eligible order |

### REST API

The API includes signup and login, profile management, restaurant search, menus, carts, orders, chat, conversation history, and preference memory. Chat and live order tracking use Server-Sent Events. Open [`/docs`](https://twiggy-genie-l8mg.onrender.com/docs) on the hosted API for the interactive OpenAPI reference.

## Run locally

Requirements: Python 3.13 (the backend container base), Node.js 20 or newer, and a Gemini API key.

1. Start the backend:

   ```bash
   cd backend
   python -m venv .venv
   source .venv/bin/activate
   pip install -r requirements-dev.txt
   cp .env.example .env
   ```

   Set `GEMINI_API_KEY` in `backend/.env`, then run:

   ```bash
   uvicorn app.main:app --reload
   ```

   The API is available at `http://127.0.0.1:8000`; its interactive docs are at `/docs`. On first start, the app creates its tables and seeds the local database from `backend/data/`.

2. In a second terminal, start the web app:

   ```bash
   cd frontend
   npm ci
   npm run dev
   ```

   Open `http://localhost:3000`. The frontend defaults to `http://127.0.0.1:8000`; if your API runs elsewhere, set `NEXT_PUBLIC_API_URL` in `frontend/.env.local`.

The local database defaults to SQLite. Set `DATABASE_URL` in `backend/.env` to use another SQLAlchemy-supported database, such as Postgres.

### Configuration

| Variable | Purpose |
|---|---|
| `GEMINI_API_KEY` | Required for Genie chat |
| `JWT_SECRET` | Signs authentication tokens; use a strong random value in production |
| `DATABASE_URL` | Database connection; defaults to `sqlite:///./twiggy.db` |
| `GEMINI_MODEL` | Main Gemini model |
| `GEMINI_FALLBACK_MODELS` | Comma-separated fallback models for transient errors |
| `GEMINI_THINKING_LEVEL` | Gemini thinking level |
| `ENVIRONMENT` | Set to `production` to enable production startup checks |
| `CORS_ORIGINS` | Comma-separated allowed browser origins |
| `NEXT_PUBLIC_API_URL` | Frontend API base URL; public, never put secrets in `NEXT_PUBLIC_` variables |

`backend/.env.example` contains the backend defaults. Production startup requires a strong `JWT_SECRET` and a configured Gemini API key.

## Tests and evaluations

Run the backend test suite:

```bash
cd backend
pytest -q
```

The tests cover authentication, commerce rules, order confirmation and lifecycle, MCP tools, the agent gate, and model failover. The agent tests use a scripted model rather than making live Gemini requests.

The evaluation dataset contains 40 sample intents. To run the HTTP evaluation against an API:

```bash
cd backend
python scripts/run_evals.py --base-url http://127.0.0.1:8000
```

Evaluations create demo users and make model requests; see [`backend/evals/RESULTS.md`](backend/evals/RESULTS.md) for the recorded run and caveats.

## Project layout

```text
backend/
  app/       FastAPI app, shared commerce/order logic, MCP server, Genie agent
  data/      Restaurant, dish, and evaluation datasets
  tests/     Backend tests
  evals/     Evaluation output and report
frontend/
  app/       Next.js app entry points and global styles
  components/Chat, cart, order tracking, profile, and UI components
  lib/       API client, weather suggestions, voice, and theme helpers
docs/        Screenshots
ARCHITECTURE.md
```

## Known limitations

- This is a simulated catalog and order lifecycle, not a connection to real restaurants or couriers.
- The demo-token endpoint has no rate limit.
- External MCP clients can set the high-value confirmation argument themselves; Genie is stricter than the tool contract.
- Schema creation uses SQLAlchemy `create_all`, not database migrations.
- The backend uses synchronous database calls in async handlers; this is suitable for the demo's scale, not a high-load service.
- Free hosting can have cold starts, and Gemini can be rate limited or temporarily unavailable.
- Speech features depend on browser support and microphone permissions.
- Group ordering is not implemented.
