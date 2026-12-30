# AgntSpark Console

The web dashboard for the [AgntSpark](https://github.com/AgntSpark1) AI agent hosting platform.

It talks to [`agntspark-gateway`](https://github.com/AgntSpark1/agntspark-gateway) over its `/v1` API. Screens call that API directly; this repository has no mock server and no fixture data layer.

Plan quotas, Stripe prices, Docker isolation, and model billing live in the gateway (and in the user's own model provider). The console displays those values when the gateway returns them. It does not enforce quotas itself.

## Routes

Defined in `src/App.tsx`. Unauthenticated visitors can open `/login`. Every other path requires a JWT in `localStorage` (`agntspark_token`). A missing token redirects to `/login`, preserving the original path in `?next=` when it is not `/`.

| Path | Auth | What the page does |
| --- | --- | --- |
| `/login` | public | Sign in or create an account. Honors `?invite=` and `?next=`. |
| `/` | required | Dashboard: agent counts, plan usage, recently updated agents. |
| `/agents` | required | Agent list, search, status filter, create, scale, delete, detail panel. |
| `/settings` | required | API keys, plan and billing, account. Admins also see invites and users. |
| `/upgrade` | required | Starts Stripe Checkout for Pro when billing is enabled. |
| any other path | required | Redirects to `/`. |

There is no dedicated agent URL such as `/agents/:id`. Selecting an agent opens `AgentDetailPanel` on `/` or `/agents`.

## Features

### Sign in and accounts

- `GET /v1/auth/registration` chooses open, invite-only, or closed sign-up (`src/hooks/useAuth.ts`, `src/pages/Login.tsx`).
- Sign-in posts `{email, password}` to `POST /v1/auth/login`. Registration posts `{email, password, name, invite_code?}` to `POST /v1/auth/register`. Both store `access_token` in `localStorage`.
- `GET /v1/auth/me` loads the signed-in user. A 401 on any non-auth request clears the token and sends the browser to `/login` (`src/api/client.ts`).
- Sign-out removes the token and clears the React Query cache. The console does not call a logout endpoint, because the gateway does not expose one.
- There is no password-reset or change-password screen in this tree.

The logged-out `/login` page also shows copy about API tokens and token packs, with a link to `https://api.agntspark.com`. The same wording is in `index.html` and `public/site.webmanifest`. Signed-in screens describe agent hosting, plans, and Stripe checkout.

### Dashboard (`/`)

- Total agents comes from `GET /v1/agents` (`total`). Running, failed/crashed, and replica counts are computed in the browser from the first page of that list (`page_size: 100`). If `has_next` is true, those three cards note that they are partial.
- Plan usage comes from `GET /v1/account/usage` and refreshes every 30 seconds: agents, running replicas, vCPU, memory, per-replica CPU/memory caps, per-agent RPM, and this month's requests, vCPU-hours, and GB-hours.
- The console does not hard-code Free/Pro quota numbers on the dashboard. It shows whatever limits the gateway returns for the signed-in account.

### Agents (`/agents`)

Create-and-deploy is one call: `POST /v1/agents` with a `deploy` block (`src/components/CreateAgentModal.tsx`).

The form can start from:

- Customer Support — image `agntspark/template-customer-support:latest`, default model `gpt-4o`
- Code Reviewer — image `agntspark/template-code-reviewer:latest`, default model `claude-sonnet-4-5`
- Blank agent — no image, so the gateway uses its default runtime image; optional system prompt
- Custom image — any image the user types

The form also sends model name, optional model API key (`api_key`), access (`private` by default, or `public`), replicas, CPU, and memory. It does not send environment variables, tags, framework, auto-scale settings, or a custom command.

A private agent that returns `access_key` shows that key once, plus a `curl` example against `{url}/invoke`.

The list loads up to 100 agents (`GET /v1/agents`). Status filtering is a query parameter. Search by name, id, model, or image runs in the browser on that page. There is no next-page control.

Each card can:

- scale up or down by one replica (`POST /v1/agents/{id}/scale` with `count: 1`)
- open the detail panel
- delete the agent (`DELETE /v1/agents/{id}`)

Scale-down is disabled at one replica. There is no stop, start, restart, or redeploy control. The console never calls `POST /v1/agents/{id}/deploy`.

### Agent detail panel

Opened from a card. It loads `GET /v1/agents/{id}` and, when the agent has running replicas:

- metrics from `GET /v1/agents/{id}/metrics`, refreshed every 10 seconds. The panel shows replica count, CPU percent, memory in MB, and memory percent of the limit. It does not show request counts, error rates, latency percentiles, or GPU figures.
- logs from `GET /v1/agents/{id}/logs?limit=200`, refreshed every 5 seconds. This is polling, not the gateway's SSE endpoints (`/logs/stream`, `/metrics/stream`).

If the gateway returns `url`, the panel links to it.

Access settings (`PATCH /v1/agents/{id}`) switch `public` / `private` and set `rate_limit_rpm` (empty restores the platform default). Private agents can list, create, and revoke access keys (`/v1/agents/{id}/access-keys`). Listed keys show `key_preview` only. A newly created key is shown once.

### Settings (`/settings`)

- **API Keys** — `GET/POST /v1/api-keys`, `DELETE /v1/api-keys/{id}`. The raw key is shown once. Later rows show `keyPreview`. Create always sends `scopes: []`.
- **Plan & Billing** — `GET /v1/billing` and `GET /v1/account/usage`. Upgrade calls `POST /v1/billing/checkout` and follows the returned Stripe URL. Manage billing calls `POST /v1/billing/portal`. Stripe returns to `/settings?billing=success|cancelled|…`. If `enabled` is false, the tab says paid plans are not open.
- **Invites** (admin) — list, create, and revoke via `/v1/admin/invites`. The raw invite code and a `/login?invite=` link are shown once.
- **Users** (admin) — `GET /v1/admin/users` and `PATCH /v1/admin/users/{id}` for role, plan (`free` or `pro`), and active flag.
- **Account** — name, email, role, plan, and user id from `GET /v1/auth/me`.

### Upgrade (`/upgrade`)

If billing is enabled and the account is not already on Pro, the page immediately calls `POST /v1/billing/checkout`. The subtitle on this page is static: `$29/month · 20 agents · 8 GB memory · 3,000 requests/min per agent`. Those figures match the gateway's current Pro plan in `agntspark-gateway` `plans.py`; the page itself does not fetch them.

## What this console does not do

These are absent from the UI, even when types or the gateway mention them:

- Stop, start, restart, or redeploy an existing agent
- Auto-scale controls (`auto_scale`, min/max replicas)
- Environment-variable editor
- Editing model, system prompt, or BYOK key after create
- Pagination past the first 100 agents
- SSE log or metric streams
- Request-level metrics, latency percentiles, token usage, or cost estimates
- Password reset, refresh tokens, or server-side logout
- Hiding write actions for the `viewer` role (the gateway still rejects those calls)
- Team management, webhooks, multi-environment deploys, or rollout strategies
- A Free vs Pro comparison table. Quota numbers on signed-in screens come from `GET /v1/account/usage`, except the static Pro line on `/upgrade`

Model usage is bring-your-own-key: the create form sends the user's provider key. The console does not sell model tokens and has no prepaid token-balance screen.

## Tech stack

| Layer | Technology |
| --- | --- |
| Framework | React 18 + TypeScript |
| Build tool | Vite 5 |
| Styling | Tailwind CSS 3 |
| Data fetching | TanStack React Query 5 |
| UI state | Zustand 4 (filters, selected agent, create modal) |
| Routing | React Router 6 |
| Icons | lucide-react |
| HTTP client | Axios |

Session state is the JWT in `localStorage`. Server state lives in React Query. Zustand holds only UI state (`src/store/agentStore.ts`).

## Project structure

```
src/
├── api/
│   ├── client.ts             # Axios client: Bearer token, 401 → /login, error normalization
│   └── types.ts              # Request payload types
├── components/
│   ├── Layout.tsx            # App shell
│   ├── Sidebar.tsx           # Nav + signed-in user + sign out
│   ├── AgentCard.tsx         # Agent summary with scale / logs / delete
│   ├── AgentDetailPanel.tsx  # URL, metrics, access keys, log tail
│   ├── CreateAgentModal.tsx  # Template / blank / custom create-and-deploy form
│   ├── BrandMark.tsx
│   └── StatusBadge.tsx
├── hooks/
│   ├── useAuth.ts            # login / register / registration mode / me / logout
│   ├── useAgents.ts          # list / get / create / patch / scale / delete / logs / metrics / access keys
│   ├── useApiKeys.ts         # list / create / revoke
│   ├── useAccount.ts         # usage, admin users
│   ├── useBilling.ts         # billing status, Stripe checkout and portal
│   └── useInvites.ts         # admin invites
├── pages/
│   ├── Login.tsx
│   ├── Dashboard.tsx
│   ├── Agents.tsx
│   ├── Settings.tsx
│   └── Upgrade.tsx
├── store/agentStore.ts       # UI state (filters, selected agent, modal)
├── types/index.ts            # Gateway response shapes used by the UI
├── App.tsx                   # Routes + auth guard
└── main.tsx
```

## Development

### Prerequisites

- Node.js 18+
- `agntspark-gateway` running locally (default `http://localhost:8080`) with Postgres and a Docker daemon — see its README.

### Run

```bash
npm install
npm run dev          # http://localhost:5173
```

The dev server proxies `/v1/*` to the gateway at `http://localhost:8080`. If that port is taken on your machine, point it elsewhere:

```bash
VITE_DEV_PROXY_TARGET=http://localhost:8899 npm run dev
```

`VITE_DEV_PROXY_TARGET` is read by `vite.config.ts` for the dev proxy only.

For a deployed build, set `VITE_API_URL` to the gateway's full `/v1` base URL (for example `https://agntapi.agntspark.com/v1`). If it is unset, the client uses `/v1` on the same origin (`src/api/client.ts`).

## Build

```bash
npm run build        # tsc -b + vite build → dist/
npm run preview
```

## CI

`.github/workflows/ci.yml` runs `npm ci`, `npm run type-check`, and `npm run build` on every push and PR.

## License

MIT © 2026 AgntSpark LLC
