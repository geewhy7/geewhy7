# Hey, I'm Greg 👋

I build small, finished things — mostly multiplayer word and party games my friends
actually play every day, self-hosted on a mini PC in my house.

## What I'm proudest of

**[diddle](https://github.com/geewhy7/diddle)** — a daily word-ladder race as a Telegram
Mini App. Deterministic date-seeded puzzles, golf-style scoring against par, and a live
group leaderboard rendered to an image by headless Chromium and updated in place in the
chat.

**[name5](https://github.com/geewhy7/name5)** — "Name 5 dog breeds", 30 seconds, go.
Free-text answers judged in real time by an LLM behind a global verdict cache that makes
a busy day cost almost nothing in API calls. Server-authoritative timing so nobody cheats.

There's also a multiplayer Phaser tower-climbing game in a private repo, and whatever
gets built next — my test audience is a group chat that files bug reports as insults.

## How I build

Python · FastAPI · React · SQLite · systemd · Cloudflare Tunnel — boring, reliable
pieces, no build step where one isn't needed. Everything runs on an always-on Ubuntu
box I administer myself (Docker services, Tailscale/WireGuard, reverse tunnels).

I care about the unglamorous parts: HMAC-verified auth, server-side anti-cheat,
graceful fallbacks when a renderer dies, and caching strategies that turn dollars
into fractions of a cent.
