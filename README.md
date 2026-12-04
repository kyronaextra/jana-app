# JANA Mini App

A static Telegram Mini App for JANA, the payment brain of Sovereign Nexus.

A compact interface for inspecting state and sending requests back to the bot.

## Architecture

This repository has no backend, no API, and no keys. The page makes no network calls (`connect-src 'none'` in its Content-Security-Policy).

- Open it from the JANA Telegram bot (the **Open JANA** button, or `/app`). The bot puts a short-lived, read-only snapshot in the URL fragment (`#d=...`), which is never sent to GitHub Pages.
- Forms go back to the bot through `Telegram.WebApp.sendData`. This page cannot send or move funds; a send still needs a Confirm button in the chat.
- Testnet only (Arbitrum Sepolia, the x402JANA test token). Settlement is controlled by the bot, not this page.

## Preview

GitHub Pages: https://kyronaextra.github.io/jana-app/

## Files

- `index.html` — page structure.
- `app.js` — Telegram integration and interface behavior.
- `style.css` — visual styles.
- `.nojekyll` — GitHub Pages static publishing marker.
