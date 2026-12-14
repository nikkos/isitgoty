# Is it GOTY?

A scrolling data story at [isitgoty.com](https://isitgoty.com/): does the best game really win Game of the Year at The Game Awards? Every winner from 2014 to 2026, checked against Metacritic critic and user scores, plus the strong games left off the shortlist.

## Files

- `public/index.html`: the whole site in one file (styles, data and scripts inline)
- `favicon.*`, `apple-touch-icon.png`, `icon-*.png`, `site.webmanifest`: icons
- `og.png`: social sharing image (1200×630)
- `public/data/goty.csv`: the dataset behind the story

## Deploy

Static site, no build step. It deploys as a Cloudflare Worker with static assets (`wrangler.jsonc`, served from `public/`). With the repository connected in Workers Builds, every push to `main` runs `npx wrangler deploy`.

Designed and developed by Nikos Lamprakakis with Claude Opus.
