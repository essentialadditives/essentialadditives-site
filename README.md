# Essential Additives — static site ($0/month hosting)

A static copy of www.essentialadditives.com, exported from Webador on 27 Nov 2026. Every image, font, stylesheet and script is in this folder, so the site keeps working after the Webador subscription is cancelled.

```
index.html                     -> /
about-us/index.html            -> /about-us
industries-served/index.html   -> /industries-served
supplier-partners/index.html   -> /supplier-partners
assets/                        images, fonts (Roboto, Montserrat, icon font), CSS, JS
CNAME  robots.txt  sitemap.xml  favicon.ico  .nojekyll
```

Preview locally: `python3 -m http.server 8000` in this folder, then open http://localhost:8000
(Serve it over HTTP. Opening the files directly with file:// will not work, because links start at the site root.)

To edit text: open the page's `index.html`, search for the sentence, change it, then commit or redeploy.

## Option A: GitHub Pages (free)
1. Create a free GitHub account and a new **public** repository, e.g. `essentialadditives-site`.
2. Upload everything in this folder to the repository root (*Add file → Upload files*, drag in the contents including `CNAME` and `.nojekyll`), then commit.
3. Go to *Settings → Pages → Build and deployment*. Set Source to **Deploy from a branch**, Branch to **main**, and folder to **/(root)**, then save.
4. Under *Custom domain*, `essentialadditives.com` should appear (from the CNAME file). Once DNS works (see below), tick **Enforce HTTPS**.

## Option B: Cloudflare Pages (free)
*Workers & Pages → Create → Pages → Upload assets*. Drag in this folder and deploy. Then go to *Custom domains → Set up a domain* and add `essentialadditives.com` and `www.essentialadditives.com`. Cloudflare ignores the `CNAME` file.

## Option C: Netlify Drop (free)
Go to https://app.netlify.com/drop and drag this folder onto the page. Then go to *Domain management → Add a domain* and add `essentialadditives.com`.

## DNS for essentialadditives.com (at your domain registrar)
Before you change anything, delete the current Webador A/CNAME records for `@` and `www`. Leave the MX/TXT email records alone if you still use that mailbox.

**GitHub Pages**
| Type | Host | Value |
|---|---|---|
| A | @ | 185.199.108.153 |
| A | @ | 185.199.109.153 |
| A | @ | 185.199.110.153 |
| A | @ | 185.199.111.153 |
| CNAME | www | `<your-github-username>.github.io` |

GitHub redirects `www` to the apex automatically. The pages declare `https://www.essentialadditives.com/` as canonical, the same as on Webador. If you want `www` to be the main address, change `CNAME` to `www.essentialadditives.com`.

**Netlify:** A `@` → `75.2.60.5`, and CNAME `www` → `<site>.netlify.app`.
**Cloudflare Pages:** if the domain's DNS is on Cloudflare, adding the custom domain creates the records for you. Otherwise use CNAME `www` → `<project>.pages.dev`.

DNS changes usually take a few minutes to a few hours. HTTPS is free on all three hosts.

## What changed compared with the Webador version
- Removed: Plausible analytics, the Google Analytics ID, Webador publish/login hooks, and the "Powered by Webador" footer credit.
- Kept: Webador's front-end rendering JavaScript, served locally from `assets/website-rendering/` so the mobile menu, sticky header and image behaviour work the same way. It makes no requests to Webador.
- Fixed two broken links in the live site's contact block. They had a placeholder `tel:[[phonenumber]]` and a cut-off `mailto:contact@essential`. They now point to `tel:+13073129900` and `mailto:contact@essentialadditives.com`. The visible text is unchanged.
- Added `favicon.ico` (made from the logo). The Webador site had none.
- Forms: the site has no contact forms, so none needed setting up. If you add one later, use a free service such as Formspree (`<form action="https://formspree.io/f/XXXX" method="POST">`) or Web3Forms.
