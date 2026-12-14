<div align="center">
  <img src="./logo.png" alt="NerdVault Logo" width="120" />
  <h1>NerdVault</h1>
  <p>
    <strong>A modern entertainment tracking and social platform for Movies, TV Shows, Anime, and Video Games — all in one unified sanctuary.</strong>
  </p>

  <p>
    <a href="./LICENSE">
      <img src="https://img.shields.io/badge/License-MIT-blue.svg" alt="License: MIT" />
    </a>
    <img src="https://img.shields.io/badge/React-19-61DAFB?logo=react&logoColor=white" alt="React 19" />
    <img src="https://img.shields.io/badge/TypeScript-5.9-3178C6?logo=typescript&logoColor=white" alt="TypeScript 5.9" />
    <img src="https://img.shields.io/badge/Tailwind_CSS-v4-06B6D4?logo=tailwindcss&logoColor=white" alt="Tailwind CSS v4" />
    <img src="https://img.shields.io/badge/Cloudflare-D1_%26_Pages-F38020?logo=cloudflare&logoColor=white" alt="Cloudflare D1 & Pages" />
  </p>
</div>

---

## Features

- **Unified Media Catalog** — Discover and track Movies, TV Shows, Anime, and Video Games through a single harmonized interface powered by **TMDB**, **AniList**, and **IGDB**.
- **Personal Vault & Custom Shelves** — Organize your watched/completed titles, maintain a wishlist, rate media, and group favorites into custom shelves with instant optimistic UI updates.
- **Fast Discovery & Caching** — Smart in-memory caching and in-flight request deduplication keep browsing responsive while protecting upstream API rate limits.
- **Social Experience** — Connect with friends, manage friend requests, receive notifications, and explore user profiles.
- **Dual-Mode Cloudflare D1** — Connects to Cloudflare D1 over HTTPS during local development and uses zero-overhead native D1 bindings in production on Cloudflare Pages/Workers.

## Tech Stack

| Layer | Technologies |
| --- | --- |
| **Frontend** | React 19, TypeScript 5.9, Vite, Tailwind CSS v4, Radix UI, Framer Motion, Lucide Icons, Wouter, TanStack React Query |
| **Backend** | Express 5, Node.js, Cloudflare Pages Functions |
| **Database** | Cloudflare D1, Drizzle ORM (SQLite Core) |
| **Media Sources** | TMDB (Movies & TV), AniList (Anime), IGDB (Games) |
| **Monorepo & Tooling** | pnpm Workspaces, Zod, Prettier, esbuild |

## Project Structure

```text
Nerd-Vault/
├── artifacts/
│   ├── nerdvault/          # React 19 + Vite frontend application
│   │   └── src/
│   │       ├── pages/      # Home, Vault, Discover, MediaDetail, Friends, Profile
│   │       ├── components/ # Layout, media cards, shelves, social & auth modals
│   │       ├── context/    # AuthContext and VaultContext
│   │       └── lib/        # Type-safe API client
│   └── api-server/         # Express 5 REST API server
│       └── src/
│           ├── routes/     # auth, catalog, vault, shelves, social, profile, health
│           └── services/   # tmdb, anilist, igdb, cache, catalog-aggregator
├── functions/
│   └── api/                # Cloudflare Pages Functions API entry point
├── lib/
│   ├── db/                 # Drizzle ORM schema, dual-mode D1 client, repository
│   └── api-zod/            # Shared Zod schemas and generated types
├── scripts/                # Utility and maintenance scripts
├── dev-runner.mjs          # Local development runner (starts API + Web together)
├── run_local.bat           # Windows one-click local launcher
└── wrangler.toml           # Cloudflare Pages & D1 configuration
```

## Getting Started

### Prerequisites

- [Node.js](https://nodejs.org/) (v20+ recommended)
- [pnpm](https://pnpm.io/) (v10+)

### 1. Clone the repository

```bash
git clone https://github.com/RaffayCantCode/Nerd-Vault.git
cd Nerd-Vault
```

### 2. Install dependencies

```bash
pnpm install
```

### 3. Configure environment variables

Create a `.env.local` file in the project root with your credentials:

```env
# Cloudflare D1 (for local dev over REST API)
CLOUDFLARE_ACCOUNT_ID=your_cloudflare_account_id
CLOUDFLARE_D1_DATABASE_ID=your_d1_database_id
CLOUDFLARE_API_TOKEN=your_cloudflare_api_token

# Media API Keys
TMDB_API_KEY=your_tmdb_api_key
IGDB_CLIENT_ID=your_igdb_client_id
IGDB_CLIENT_SECRET=your_igdb_client_secret

# Optional
PORT=5000
LOG_LEVEL=info
```

### 4. Run locally

Start both the backend API (`http://localhost:5000`) and frontend (`http://localhost:3000`) together:

```bash
pnpm dev
```

Or on Windows, double-click `run_local.bat` to launch the dev servers and open the app automatically.

You can also run each service individually:

```bash
# Backend API server (port 5000)
pnpm --filter @workspace/api-server run dev

# Frontend Vite dev server (port 3000)
pnpm --filter @workspace/nerdvault run dev
```

## Available Scripts

| Command | Description |
| --- | --- |
| `pnpm dev` | Starts both the API server and frontend dev server |
| `pnpm run typecheck` | Runs TypeScript type-checking across all workspace packages |
| `pnpm run build` | Type-checks and builds both the frontend and API server |

## Deployment

NerdVault is configured for **Cloudflare Pages** with **Cloudflare D1** via [`wrangler.toml`](./wrangler.toml):

- **Build command:** `pnpm run build`
- **Build output directory:** `artifacts/nerdvault/dist/public`
- **D1 Binding:** `DB`

Set your production environment variables / secrets (`TMDB_API_KEY`, `IGDB_CLIENT_ID`, `IGDB_CLIENT_SECRET`, etc.) in the Cloudflare Pages dashboard.

## Contributing

Contributions are welcome! To get started:

1. Fork the repository.
2. Create a feature branch (`git checkout -b feat/your-feature`).
3. Commit your changes (`git commit -m "Add your feature"`).
4. Push to your branch (`git push origin feat/your-feature`).
5. Open a Pull Request.

## License

This project is licensed under the **MIT License** — see the [LICENSE](./LICENSE) file for details.
