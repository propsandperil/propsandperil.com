# Props & Peril website — propsandperil.com

A plain static site (HTML + CSS, no build step, no external dependencies).
Sales are NOT live yet: the site says "Available soon" and has no buy buttons
or prices. When sales open, the buy buttons will point at Gumroad (primary)
and Etsy (secondary).

## Files

- `index.html` — Home: hero, what a chapter pack is, Chapter 1 preview, Gehenna, socials
- `chapter-1.html` — Chapter 1: The Raid on Sunfield, pack contents
- `about.html` — About the studio and the world of Gehenna
- `styles.css` — all styling (dark charcoal + gold, from the brand logo)
- `assets/` — images:
  - `logo.png` — approved company logo v4 (white background)
  - `logo-dark.png` — dark variant (charcoal background, gold text), used in the footer
  - `logo-transparent.png` — transparent variant
  - `favicon.png` — die-only avatar, used as the browser icon and header mark
  - `chapter1-cover.png` — Chapter 1 cover art (1024×1536, no baked-in text)
  - `hero-sunfield.png` — homepage hero image (ChatGPT, see `assets/README.md`)
  - `gehenna-landscape.png` — Gehenna landscape banner (ChatGPT, see `assets/README.md`)
  - `tabletop-minis.png` — optional tabletop photo-style image (ChatGPT, see `assets/README.md`)

## Hosting — GitHub Pages (free, $0/year)

Chosen because it is free, serves plain static files, gives automatic HTTPS,
and works with DNS staying at GoDaddy — no nameserver move, no monthly fee.
(Cloudflare Pages was the runner-up, but it requires moving the domain's
nameservers to Cloudflare for an apex domain, which is more work.)

### What Scott needs to do (about 20 minutes)

1. Create a free GitHub account at github.com (if he does not have one).
   Note the username — it is needed in step 4.
2. Create a new public repository (e.g. named `propsandperil.com`) and upload
   every file in this `website/` folder to the repository's main branch
   (drag-and-drop in the GitHub web UI works).
3. In the repository: Settings → Pages → "Build and deployment", Source:
   "Deploy from a branch", Branch: `main`, folder `/ (root)`. Save.
4. In the same Pages settings, under "Custom domain", enter
   `propsandperil.com` and save. (GitHub adds a CNAME file automatically.)
   Then tick "Enforce HTTPS" once it becomes available (it can take up to
   an hour after the DNS records below propagate).
5. In GoDaddy (the domain's registrar): delete the existing parking-page
   `A` record for `@` if one is listed, then add these DNS records:

| Type  | Host | Value               | TTL  |
|-------|------|---------------------|------|
| A     | @    | 185.199.108.153     | 3600 |
| A     | @    | 185.199.109.153     | 3600 |
| A     | @    | 185.199.110.153     | 3600 |
| A     | @    | 185.199.111.153     | 3600 |
| CNAME | www  | USERNAME.github.io  | 3600 |

Replace `USERNAME` with the GitHub username from step 1. (Record values
verified against GitHub's own docs, "Managing a custom domain for your
GitHub Pages site", checked 2026-12-04.)

Optional, for IPv6: four AAAA records for `@` pointing at
`2606:50c0:8000::153`, `2606:50c0:8001::153`, `2606:50c0:8002::153`,
`2606:50c0:8003::153`. Not required.

6. Wait for DNS to propagate (up to 24 hours, usually under an hour), then
   open https://propsandperil.com and confirm the site loads with HTTPS.

### After launch

- When Chapter 1 goes on sale, replace the "Available soon" badges with buy
  buttons: Gumroad first (primary), Etsy second. Do not link an Etsy listing
  to Gumroad checkout — Etsy forbids sending buyers off-platform to pay.
- To update the site later, edit a file in the GitHub repository; GitHub
  Pages republishes automatically within a minute or two.
