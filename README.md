# JANA Mini App

A **static** Telegram Mini App for JANA, the payment brain of Sovereign Nexus.

This repository has no backend, no API, and no keys. The page makes no network calls (`connect-src 'none'` in its Content-Security-Policy).

- Open it from the JANA Telegram bot (the **Open JANA** button, or `/app`). The bot puts a short-lived, read-only snapshot in the URL fragment (`#d=...`), which is never sent to GitHub Pages.
- Forms go back to the bot through `Telegram.WebApp.sendData`. This page cannot send or move funds; a send still needs a Confirm button in the chat.
- Testnet only (Arbitrum Sepolia, the x402JANA test token). Settlement is controlled by the bot, not this page.

GitHub Pages: https://kyronaextra.github.io/jana-app/

The repo contains only `index.html`, `app.js`, `style.css`, and this README.
