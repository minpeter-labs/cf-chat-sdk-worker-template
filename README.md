# cf-chat-sdk-worker-template

Minimal [Cloudflare Workers](https://developers.cloudflare.com/workers/) + [Chat SDK](https://chat-sdk.dev) Telegram echo bot.

Production uses Telegram webhooks. Local dev uses a poll relay that forwards `getUpdates` to `wrangler dev`, so the same webhook handler runs locally and in production.

## Setup

```bash
pnpm install
cp .dev.vars.example .dev.vars
```

Fill in `.dev.vars`:

- `TELEGRAM_BOT_TOKEN`
- `TELEGRAM_WEBHOOK_SECRET_TOKEN`
- `TELEGRAM_BOT_USERNAME` (optional)
- `WORKER_PUBLIC_URL` (for deploy)

Set Worker secrets for production:

```bash
wrangler secret put TELEGRAM_BOT_TOKEN
wrangler secret put TELEGRAM_WEBHOOK_SECRET_TOKEN
```

## Local dev

```bash
pnpm dev
```

Runs `wrangler dev` and the Telegram poll relay in parallel.

## Deploy

```bash
pnpm deploy
```

Deploys the Worker, then registers the production Telegram webhook.

When switching back from local dev to production, run `pnpm deploy:webhook` (or `pnpm deploy`) because the relay deletes the Telegram webhook while polling.

## Scripts

| Script | Description |
|--------|-------------|
| `pnpm dev` | Local Worker + poll relay |
| `pnpm deploy` | Deploy Worker + set prod webhook |
| `pnpm deploy:worker` | `wrangler deploy` only |
| `pnpm deploy:webhook` | `setWebhook` only |
| `pnpm typecheck` | TypeScript check |