# bagi.dev.br

[![License: GPL v2](https://img.shields.io/badge/License-GPL_v2-blue.svg?style=flat-square)](./LICENSE)
[![Built with Astro](https://img.shields.io/badge/Astro-4.x-BC52EE?style=flat-square&logo=astro&logoColor=white)](https://astro.build)
[![TypeScript](https://img.shields.io/badge/TypeScript-5.x-3178C6?style=flat-square&logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![Hosted on GitHub Pages](https://img.shields.io/badge/GitHub_Pages-Live-222222?style=flat-square&logo=github&logoColor=white)](https://bagi.dev.br)

Personal website, bilingual blog (`pt`/`en`), and project documentation hub at [bagi.dev.br](https://bagi.dev.br). Static by default with Astro and TypeScript, pulling live or build-cached data from external APIs and Nostr.

---

## Features

- **Bilingual blog (`pt` / `en`):** Locale routing with mirrored language switching, Zod-validated Markdown collections (`src/content/config.ts`), Shiki highlighting, and GitHub-style alerts.
- **Remote project docs:** Fetches `README.md` and `docs/` trees from GitHub repositories (`src/lib/github-docs/`), caches by commit SHA, and renders sidebar navigation and pagination.
- **Scrobbling stats:** ListenBrainz primary with Last.fm fallback (`src/lib/scrobbles/`), build-time static snapshots, client hydration, and taste comparison.
- **Nostr guestbook:** Serverless shoutbox/shoutwall with ephemeral keypairs, relay sync (`npm run gb:sync`), moderation filters, and NIP-10 CLI replies (`npm run gb:reply`).
- **IndieWeb & feeds:** Microformats2 (`h-card`, `h-entry`), `rel="me"`, Webmention discovery, 88x31 badges, webrings, `/blogroll.opml`, `/rss.xml`, and `/feed.json`.
- **Home widgets & 404 shell:** Clock/weather (`America/Bahia`), Git changelog, rotating memes, matrix background, and an interactive terminal on `404.astro`.

---

## Quickstart

```bash
npm install
npm run dev      # Start local dev server at http://localhost:4321
npm run build    # Type-check and build static site into dist/
npm run preview  # Preview production build locally
```

Other useful scripts:

```bash
npm run build:fast   # Build without astro check
npm run build:fresh  # Force-refresh remote docs cache and rebuild
npm run gb:sync      # Snapshot Nostr guestbook events to src/data/guestbook.json
npm run gb:reply     # Sign and publish a NIP-10 reply via CLI
```

---

## Configuration

All environment variables are optional (`.env` in the project root):

| Variable | Type | Default | Description |
| :--- | :--- | :--- | :--- |
| `PUBLIC_LISTENBRAINZ_USERNAME` | `string` | `bagi-sh` | ListenBrainz profile used for scrobbling stats. |
| `PUBLIC_LASTFM_USERNAME` | `string` | `nerokkj` | Last.fm fallback username. |
| `PUBLIC_LASTFM_API_KEY` | `string` | `—` | Last.fm API key for fallback and taste comparison. |
| `GITHUB_TOKEN` | `string` | `—` | GitHub PAT to raise rate limits when fetching remote docs. |

---

## Project Structure

```text
├── public/         # Static assets, icons, 88x31 badges, memes (CC BY-NC-SA 4.0)
├── scripts/        # Guestbook sync & NIP-10 reply CLIs
├── src/
│   ├── components/ # Astro UI modules (home/, blog/, docs/, indieweb/, shoutwall/)
│   ├── config/     # Site identity, navigation, and IndieWeb metadata
│   ├── content/    # Bilingual Markdown collections & Zod schemas (CC BY-NC-SA 4.0)
│   ├── data/       # Project entries, guestbook snapshot, moderation lists
│   ├── i18n/       # PT/EN UI dictionary (ui.ts)
│   ├── layouts/    # Global HTML shell and metadata
│   ├── lib/        # Core logic (blog, github-docs/, scrobbles/, nostr/, cli-engine)
│   ├── pages/      # File-based PT/EN routes, RSS/JSON/OPML feeds, 404 shell
│   └── styles/     # Design tokens and modular stylesheets
├── LICENSE         # GPL v2.0 (source code)
└── LICENSE-CONTENT # CC BY-NC-SA 4.0 (writing & original media)
```

---

## Licensing

- **Code ([`LICENSE`](./LICENSE)):** Source code, scripts, styles, and configuration are licensed under **GPLv2**.
- **Content & Media ([`LICENSE-CONTENT`](./LICENSE-CONTENT)):** Writing, bio texts, and original media in `src/content/` and `public/` are licensed under **CC BY-NC-SA 4.0**. Third-party badges and assets keep their original licenses.
