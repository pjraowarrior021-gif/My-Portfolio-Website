<p align="center">
  <img src="docs/images/hero-banner.jpg" alt="FolioForge 3D — browser-based WebGL portfolio studio" width="100%" />
</p>

<h1 align="center">FolioForge 3D</h1>

<p align="center">
  Fill out one simple datasheet, try it across 32 WebGL templates right in your browser, and export a standalone HTML site, multi-page ZIP, or printable resume PDF. No backend needed.
</p>

<p align="center">
  <a href="https://pjraowarrior021-gif.github.io/my-portfolio-website/"><img alt="Live Demo" src="https://img.shields.io/badge/Live_Demo-Open_Studio-C2410C?style=flat-square&logo=githubpages&logoColor=white" /></a>
  <img alt="React 19" src="https://img.shields.io/badge/React-19-61DAFB?style=flat-square&logo=react&logoColor=black" />
  <img alt="Three.js" src="https://img.shields.io/badge/Three.js-0.187-111827?style=flat-square&logo=threedotjs&logoColor=white" />
  <img alt="Tailwind CSS v4" src="https://img.shields.io/badge/Tailwind-v4-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white" />
  <img alt="Rust WASM" src="https://img.shields.io/badge/Rust-WASM-DEA584?style=flat-square&logo=rust&logoColor=black" />
</p>

<p align="center">
  <a href="https://pjraowarrior021-gif.github.io/my-portfolio-website/">Live Demo</a> ·
  <a href="#screenshots">Screenshots</a> ·
  <a href="#what-it-does">What it does</a> ·
  <a href="#run-it-locally">Setup</a> ·
  <a href="DESIGN.md">Design notes</a>
</p>

---

## Screenshots

<table>
  <tr>
    <td width="42%">
      <a href="docs/images/desktop-hero.png"><img src="docs/images/desktop-hero.png" alt="FolioForge 3D hero view" width="100%" /></a>
      <br /><p align="center"><sub><b>Hero</b> — live 3D canvas &amp; editorial type</sub></p>
    </td>
    <td width="42%">
      <a href="docs/images/desktop-preview.png"><img src="docs/images/desktop-preview.png" alt="FolioForge 3D preview" width="100%" /></a>
      <br /><p align="center"><sub><b>Studio</b> — datasheet editor &amp; templates</sub></p>
    </td>
    <td width="16%">
      <a href="docs/images/mobile.png"><img src="docs/images/mobile.png" alt="FolioForge 3D mobile view" width="100%" /></a>
      <br /><p align="center"><sub><b>Mobile</b></sub></p>
    </td>
  </tr>
</table>

## What it does

- **32 WebGL templates + classic view:** Powered by React Three Fiber, Three.js, GSAP, and Lenis. Heavy 3D scenes lazy-load and recover cleanly if a WebGL context drops.
- **Edit right on the page:** Update your stack, cover images, skills, experience, notes, and portrait photo inline on desktop or mobile.
- **Thoughtful reading feel:** Pairs Fraunces, Schibsted Grotesk, and IBM Plex Mono with a quick first-visit guide, `Cmd+K` command palette, smooth view transitions, and case study layouts.
- **Take it with you:** Export a single-file HTML portfolio, shader hero, 3D snapshot, multi-page ZIP, or resume PDF — or publish with your own token.
- **Easy hosting:** Ready-made configs for GitHub Pages (`.github/workflows/backup-pages.yml`), Vercel (`vercel.json`), Netlify (`netlify.toml`), Railway (`railway.json`), and Cloudflare Pages.

## Run it locally

### What you'll need

- **Node.js** (see `.nvmrc` for the recommended version)

### Steps

```bash
git clone https://github.com/pjraowarrior021-gif/my-portfolio-website.git
cd my-portfolio-website
npm ci
npm run dev
```

Open the local URL Vite prints in your terminal.

Useful scripts:

```bash
npm test                     # Run Node unit tests
npm run build                # Type-check & build into dist/
npm run verify:export        # Double-check exported bundles
npm run backup:serve         # Serve the backup build locally
python scripts/audit_templates.py
```

## Project layout

```text
src/                 React 19 UI, components, hooks, templates, data & utils
crates/folio-wasm/   #![no_std] Rust WASM crate compiled to public/folio_wasm.wasm
public/              Static assets, woff2 fonts, og.png, favicon, sitemap
scripts/             Test runner, template audit, export verifier, backup server
tests/               Node unit tests (portfolioUtils.test.mjs)
```

For the paper-and-ink design system details, see [DESIGN.md](DESIGN.md).
