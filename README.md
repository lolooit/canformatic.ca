# canformatic.ca

Company website for **Canadian Informatic Technologies Inc.** — a single-page
static site (plain HTML/CSS, no framework, no build step).

Live at: https://canformatic.ca (and https://canformatic.com)

## What is on the site

- Who we are — the company story, incorporation facts (BC1619509, incorporated
  December 2, 2026), registered office, founders.
- Mission, vision, values — from the company brand book.
- What we build — GreenPay, LoRUN, Vancouver Business Data, LoNews.
- Focus — cloud architecture, custom software, digital project delivery.
- Founders — Abdoreza Hassani Torshizi and Elias Ameli.
- Contact — hello@canformatic.ca.

Every claim on the site comes from verified facts only: the incorporation
record, the brand book, and the founders. No invented clients, testimonials,
or numbers.

Brand: Deep Navy `#0B1F3A`, Steel Blue `#2E5E8C`, Canada Red `#D90429`
(accent only), Mist `#F2F4F7`, Charcoal `#1A2230`. Type: Inter. Logo:
wordmark + pixel maple leaf (`assets/`).

## Deploy — repo → push → Amplify auto-deploy

This site deploys the owner's standard way: **push to `main` = deploy**.
There are no manual console deploys and no direct CLI deploys of the site
after the one-time Amplify app setup.

One-time setup (done once, by the owner):

1. Push this repo to GitHub (`lolooit/canformatic.ca`).
2. In the AWS Amplify console, create a new app from that GitHub repo,
   branch `main`, with auto-deploy turned **on**.
3. Amplify reads `amplify.yml` from the repo root and serves the static
   files. No build step runs.
4. Connect the custom domains `canformatic.ca` and `canformatic.com` in
   the Amplify app (domain management). DNS for both domains already
   delegates to Route 53.

After that, every `git push` to `main` triggers an Amplify build and deploy
automatically. Nothing else to do.

## amplify.yml — buildSpec only

`amplify.yml` contains **only** the buildSpec. It deliberately has no
`customRules` / redirects section: Amplify Hosting ignores customRules
written in `amplify.yml` (verified November 2026 on lolooit.ca — rules
written there never fired). If a redirect or rewrite is ever needed, apply
it separately with:

```bash
aws amplify update-app --app-id <APP_ID> --custom-rules file://custom-rules.json
```

and verify with `aws amplify get-app --app-id <APP_ID>`. That command is
not part of this repo and is not run by the deploy.

## Local preview

```bash
python3 -m http.server 8000
# open http://localhost:8000
```
