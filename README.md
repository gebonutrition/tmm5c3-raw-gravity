# TMM5C3 — Raw Gravity × Take My Muffin

Copy of `tmm5c2-raw-gravity` with the same responsive design, content, forms, and seamless marquee.

## What changed for TMM5C3

- All Amazon CTAs use Attribution ID `EF836D7E9316F5005FD796CC068EFD49`.
- Newsletter submissions go to Klaviyo list `TyKHnV`. Configure the private API key in Vercel Environment Variables.
- No tracking pixels are installed: there are no TikTok or Meta pixel script references, no pixel files, and no pixel event calls.
- The marquee uses two identical groups and translates the track by `-50%` for a continuous loop on desktop and mobile.
- Telegram notifications are optional and best-effort if `TG_BOT_TOKEN` and `TG_CHAT_ID` are configured.

## Environment variables

Set these in Vercel for Production and Preview:

- `KLAVIYO_API_KEY` — full private Klaviyo API key.
- `KLAVIYO_LIST_ID` — `TyKHnV`.
- `TG_BOT_TOKEN` — Telegram bot token, stored only in Vercel Environment Variables.
- `TG_CHAT_ID` — Telegram destination chat; defaults in code/example to `1540072090`.

## Vercel deployment

Static HTML is served from the project root, with the serverless handler at `/api/subscribe.js`. No build command or output directory is required. Attach `tmm5c3.rawgravity.coffee` after the first deployment.

The Vercel Function logs lead metadata (timestamp, landing, source, creative, page), not the email address. This project does not create `data/leads.ndjson`; Telegram is the optional lead notification channel.
