# ABN Kids Coloring · public website

Static pages for the ABN Kids Coloring Android app (`com.abngames.abnkids.coloring`), served by GitHub Pages from the root of `main`.

| Page | Use |
|---|---|
| `index.html` | About the app, ways to color, screenshots and family promises |
| `privacy.html` | Privacy policy: Google Play **Privacy policy** URL |
| `support.html` | Help for grown-ups and contact: Play **Website** and support links |
| `404.html` | GitHub Pages not-found page (absolute paths assume the repository name below) |

Public address (GitHub Pages serves a project site at `/<repository name>/`, so the GitHub repository must be named `abnkids-coloring`):

- Home: https://abnapps.github.io/abnkids-coloring/
- Privacy: https://abnapps.github.io/abnkids-coloring/privacy.html
- Help: https://abnapps.github.io/abnkids-coloring/support.html

If the address changes, update the `og:image` URL in `index.html` and the `/abnkids-coloring/` paths in `404.html`.

## Content rules

- Every claim must match the shipped build. `privacy.html` must stay word for word with the in-app policy (`Assets/Resources/PrivacyPolicy.json` in ABNKids.Coloring). Recheck the privacy and help pages against each release and update the **Updated** date when anything changes.
- No third-party scripts, fonts, analytics or embeds. `meta referrer=no-referrer` stays on every page.
- Images in `assets/` are resized from approved artwork. Do not redraw the logo:
  - `abn-kids-wordmark.png` from ABNKids.Branding `brand/abn-kids-wordmark.png`
  - `favicon-32.png` and `apple-touch-icon.png` from ABNKids.Branding `brand/coloring/coloring-play.png`
  - `feature-1024x500.jpg` from ABNKids.Branding `brand/coloring/coloring-feature.png`
  - `screens/*.jpg` at 1280 × 720 from the V1.1 Play phone screenshots in ABNKids.Coloring `Artwork/Brand/ABNKidsColoring-V1.1/GooglePlay/Screenshots/Phone-1920x1080`
- Fonts: Fredoka SemiBold and Nunito Medium under the SIL Open Font License (`assets/fonts/*-OFL.txt`).
