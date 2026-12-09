# Flying Penguin Development website

Static site for Flying Penguin Development, hosted on GitHub Pages. It has no build step: every page is plain HTML.

## Pages

| Path        | File                 | Use                                    |
|-------------|----------------------|----------------------------------------|
| `/`         | `index.html`         | Home page                              |
| `/privacy/` | `privacy/index.html` | Privacy Policy URL for App Store Connect |
| `/support/` | `support/index.html` | Support URL for App Store Connect      |
| `/apps/alignermate/` | `apps/alignermate/index.html` | AlignerMate listing (Marketing URL) |
| `/apps/45-collector/` | `apps/45-collector/index.html` | 45 Collector listing (Marketing URL) |
| `/apps/moatkeeper/` | `apps/moatkeeper/index.html` | Moatkeeper listing (Marketing URL) |
| `/apps/wingtrip/` | `apps/wingtrip/index.html` | Wingtrip listing (Marketing URL) |
| (any 404)   | `404.html`           | Not-found page                         |

Shared styles live in `assets/style.css` (a black, white, and orange palette that follows the device's light/dark setting). `assets/penguin.svg` is the logo and favicon: a penguin in goggles flying a black propeller plane as it climbs, on an orange rounded-square tile. `.nojekyll` tells GitHub Pages to serve the files as they are.

## App Store Connect URLs

The site is served at the custom domain `flyingpenguin.dev`, set by the `CNAME` file (`serverfarm3r.github.io` redirects there). Use these URLs:

| App | Privacy Policy URL | Support URL | Marketing URL |
|---|---|---|---|
| AlignerMate | `https://flyingpenguin.dev/privacy/#alignermate` | `https://flyingpenguin.dev/support/#alignermate` | `https://flyingpenguin.dev/apps/alignermate/` |
| 45 Collector | `https://flyingpenguin.dev/privacy/#45-collector` | `https://flyingpenguin.dev/support/#45-collector` | `https://flyingpenguin.dev/apps/45-collector/` |
| Moatkeeper | `https://flyingpenguin.dev/privacy/#moatkeeper` | `https://flyingpenguin.dev/support/#moatkeeper` | `https://flyingpenguin.dev/apps/moatkeeper/` |
| Wingtrip | `https://flyingpenguin.dev/privacy/#wingtrip` | `https://flyingpenguin.dev/support/#wingtrip` | `https://flyingpenguin.dev/apps/wingtrip/` |

App icons in `assets/apps/` are 256 px copies of each app's 1024 px `AppIcon`. When an app goes live, swap its "Coming soon" badge for an App Store link.

## Deploying

1. Push this repository to GitHub as `ServerFarm3r.github.io` under the `ServerFarm3r` account. For a user or organization site, the repository name must be `<account>.github.io`.
2. In the repository, go to **Settings → Pages**, set **Source** to *Deploy from a branch*, and pick `main` / `/ (root)`.

## Editing

- **Contact email:** `support@flyingpenguin.dev` appears in `privacy/index.html` and `support/index.html`. Search for it to replace it everywhere.
- **Privacy policy:** update the effective date whenever you change the policy. Keep it consistent with the privacy answers ("nutrition labels") you give in App Store Connect.
- **Header and footer:** these are repeated in every HTML file, so update all of them when you change them.
- **Privacy policy per app:** each app has its own section. Keep it in step with what the app actually does (network calls, permissions, uploads).

## Local preview

```bash
python3 -m http.server 8000
```

Then open http://localhost:8000.
