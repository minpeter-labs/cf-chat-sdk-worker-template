# cf-chat-sdk-worker-template

Minimal [Cloudflare Workers](https://developers.cloudflare.com/workers/) + [Chat SDK](https://chat-sdk.dev) Telegram echo bot.

Production uses Telegram webhooks. Local dev uses a poll relay that forwards `getUpdates` to `wrangler dev`, so the same webhook handler runs locally and in production.

## Setup

```bash
pnpm install
cp .dev.vars.example .dev.vars
```

Fill in `.dev.vars`:

- `TELEGRAM_BOT_TOKEN` — from [@BotFather](https://t.me/BotFather)
- `TELEGRAM_WEBHOOK_SECRET_TOKEN` — separate from the bot token; generate with:

  ```bash
  openssl rand -hex 32
  ```

  Telegram only allows `A-Z`, `a-z`, `0-9`, `_`, and `-`. Do not reuse `TELEGRAM_BOT_TOKEN` (it contains `:`).
- `TELEGRAM_BOT_USERNAME` (optional)
- `WORKER_PUBLIC_URL` (for `ship:webhook`)

Log in to Cloudflare once:

```bash
pnpm exec wrangler login
```

## Local dev

```bash
pnpm dev
```

Runs `wrangler dev` and the Telegram poll relay in parallel.

## Ship (deploy)

```bash
pnpm ship
```

Runs, in order:

1. `wrangler secret bulk .dev.vars`
2. `wrangler deploy`
3. Telegram `setWebhook`

When switching back from local dev to production, run `pnpm ship` (or `pnpm ship:webhook`) because the relay deletes the Telegram webhook while polling.

## Scripts

| Script | Description |
|--------|-------------|
| `pnpm dev` | Local Worker + poll relay |
| `pnpm ship` | Secrets + deploy + prod webhook |
| `pnpm ship:secrets` | `wrangler secret bulk .dev.vars` |
| `pnpm ship:worker` | `wrangler deploy` only |
| `pnpm ship:webhook` | `setWebhook` only |
| `pnpm typecheck` | TypeScript check |