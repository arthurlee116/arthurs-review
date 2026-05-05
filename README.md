# Arthur's Review

Arthur's Review is a single-user Next.js publication app for Arthur's writing. Public content is read from SQLite metadata plus Markdown body files under `DATA_DIR`; editing happens in the private `/studio` backend.

This public repository is a source snapshot for review. Production deployment configuration, server operations, and private history are intentionally not included.

## Local Setup

```bash
pnpm install
pnpm db:migrate
pnpm seed
pnpm dev
```

Required environment variables:

- `DATA_DIR`: persistent app data directory, for example `./data`
- `SITE_URL`: canonical public URL, for example `https://blog.leesaitool.com`
- `ADMIN_PASSWORD_HASH`: generated with `pnpm hash-password`
- `SESSION_SECRET`: 32+ random characters

See `.env.example`.

## Verification

```bash
pnpm lint
pnpm typecheck
pnpm test
pnpm test:e2e
pnpm build
```

The Playwright suite seeds `DATA_DIR=./data/e2e` before starting the dev server.
