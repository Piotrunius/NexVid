# NexVid

> [!CAUTION]
> **Archived / Unmaintained:** NexVid is no longer actively maintained. Due to frequent domain changes and upstream API updates across third-party streaming providers, built-in scrapers and sources may no longer work out of the box. The codebase is preserved here as an archive and reference.

NexVid is a streaming frontend built with **Next.js (App Router)** paired with a **Cloudflare Worker** backend for CORS proxying, HLS manifest rewriting, authentication, and **Cloudflare D1** persistence.

## Features

- Aggregates streams from built-in provider integrations (`Alpha` through `Sigma`).
- Includes an HLS.js player with quality selection, captions, seek, keyboard shortcuts, and optional intro/outro skipping via TheIntroDataBase (TIDB).
- Manages user watchlists (`Planned`, `Watching`, `Completed`, `Dropped`, `On-Hold`) with import/export support.
- Persists settings in `localStorage` and synchronizes authenticated user data to Cloudflare D1.
- Proxies CORS requests and rewrites HLS manifests through a dedicated Cloudflare Worker (`worker/`).

<details>
<summary>Provider source map</summary>

| Display Name | Internal ID | Type | Upstream Target |
| :--- | :--- | :--- | :--- |
| Alpha | `febbox` | Direct | FebBox API (requires token) |
| Beta | `pobreflix` | Direct | `https://pobreflix.codes` |
| Gamma | `02moviedownloader` | Direct | `https://02moviedownloader.site` |
| Delta | `zxcstream` | Embed | `https://zxcstream.xyz` |
| Epsilon | `cinesrc` | Embed | `https://cinesrc.st` |
| Eta | `vidfast` | Embed | `https://vidfast.pro` |
| Theta | `videasy` | Embed | `https://videasy.net` |
| Iota | `vidsync` | Embed | `https://vidsync.xyz` |
| Kappa | `vidlink` | Embed | `https://vidlink.pro` |
| Sigma | `peachify` | Embed | `https://peachify.top` |

</details>

## Repository layout

```text
.
├── src/                # Next.js frontend (App Router, components, Zustand stores, providers)
├── worker/             # Cloudflare Worker proxy, auth API, D1 schema.sql, wrangler.toml
├── public/             # Static assets
├── scripts/            # Build, Pages preparation, and deployment helper scripts
├── .env.example        # Environment variable template
├── next.config.js      # Next.js configuration
├── package.json        # Frontend dependencies and scripts
└── tsconfig.json       # TypeScript configuration
```

## Requirements

- Node.js 20+
- Bun (recommended) or npm
- Cloudflare account and Wrangler CLI (for Worker and D1 database deployment)

## Local development

Copy the example environment file and install dependencies:

```bash
cp .env.example .env.local
bun install
bun run dev
```

Open `http://localhost:3000` in your browser.

### Cloudflare Worker setup

```bash
cd worker
bun install
bunx wrangler login
bunx wrangler d1 create nexvid-db
bunx wrangler d1 execute nexvid-db --file=./schema.sql
bunx wrangler deploy
```

Copy the generated `database_id` into `worker/wrangler.toml`, and set `API_URL` in `.env.local` to the deployed worker URL.

## Commands

| Command | Scope | Purpose |
| :--- | :--- | :--- |
| `bun run dev` | Frontend | Start Next.js development server |
| `bun run build` | Frontend | Generate build metadata and build production bundle |
| `bun run format` | Repo | Format codebase with Prettier |
| `bun run test` | Frontend | Run Vitest unit tests |
| `bun run test:e2e` | Frontend | Run Playwright end-to-end tests |
| `bun run worker:dev` | Worker | Start local Wrangler worker dev server |
| `bun run worker:deploy` | Worker | Deploy worker to Cloudflare |
| `bun run ship` | Both | Format, build, and run deployment pipeline |

<details>
<summary>Worker API endpoints</summary>

### Proxy endpoints

| Path | Method | Purpose |
| :--- | :--- | :--- |
| `/api/health` | GET | Worker health check |
| `/api/proxy?url=...` | GET | Generic CORS proxy for upstream sources |
| `/api/hls?url=...` | GET | HLS manifest proxy and segment URL rewriter |

Forwarded request headers: `X-Cookie` -> `Cookie`, `X-Referer` -> `Referer`, `X-Origin` -> `Origin`, `X-User-Agent` -> `User-Agent`.

### Auth and user data endpoints

| Path | Method | Purpose |
| :--- | :--- | :--- |
| `/api/auth/register` | POST | Register user and create session |
| `/api/auth/login` | POST | Sign in and receive bearer token |
| `/api/auth/me` | GET | Validate bearer token and return user profile |
| `/api/auth/logout` | POST | Invalidate active session |
| `/api/user/settings` | GET / PUT | Read or update JSON settings in D1 |
| `/api/user/watchlist` | GET / PUT | Read or update JSON watchlist in D1 |

</details>

## License

NexVid was created by [@Piotrunius](https://github.com/Piotrunius) and released under the [MIT License](LICENSE).
