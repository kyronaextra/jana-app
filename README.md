# JANA Mini App / JANA X402

[Engine](https://github.com/kyronaextra/sovereign-nexus) · [Project website](https://janax402.onrender.com/) · [Telegram bot](https://t.me/JANAX402_bot)

A lightweight Telegram interface for JANA, the intent-compilation tier of my polyglot system.

A compact interface for inspecting state and forwarding requests to the bot. It does not hold signing authority or independently verify or settle payments.

## Architecture

This repository has no PUBLIC backend, no API, and no keys. reach out to me for the integrations yourself. The page makes no network calls (`connect-src 'none'` in its Content-Security-Policy).

- Open it from the JANA Telegram bot (the **Open JANA** button, or `/app`). The bot puts a short-lived, read-only snapshot in the URL fragment (`#d=...`), which is never sent to GitHub Pages.
- Forms go back to the bot through `Telegram.WebApp.sendData`. This page cannot send or move funds; a send still needs a Confirm button in the chat.
- Testnet only (Arbitrum Sepolia, the x402JANA test token). Settlement is controlled by the bot, not this page. using it for test purposes atm. 

## Interface boundary

```mermaid
flowchart LR
    B["Telegram bot"] -->|Snapshot in URL fragment| A["Static Mini App"]
    A -->|WebApp.sendData| B
    classDef gold fill:#15130f,stroke:#c6a36b,color:#f1ede6
    class A,B gold
```

JANA / HERMES / JANUS are engine components documented in the [Sovereign Nexus repository](https://github.com/kyronaextra/sovereign-nexus). This UI is separate; its complete integration with the engine is not established by this repository. Testnet only; engine settlement is off by default; verification is not a payment sent.

## Preview

GitHub Pages: https://kyronaextra.github.io/jana-app/

To preview the static files locally, run `python3 -m http.server 8000 --bind 127.0.0.1` from the repository root. Telegram-specific interactions require the Telegram environment.

## Files

- `index.html` — page structure.
- `app.js` — Telegram integration and interface behavior.
- `style.css` — visual styles.
- `.nojekyll` — GitHub Pages static publishing marker.
