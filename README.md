# Crêperie Village Lunaire — Website / Site web

Bilingual (FR/EN) single-page website for **Crêperie Village Lunaire**,
1489 rue Sainte-Catherine Est, Montréal. No build step, no dependencies —
one `index.html` file, ready for GitHub Pages.

Site vitrine bilingue (FR/EN) d'une seule page. Aucune compilation,
aucune dépendance — un seul fichier `index.html`, prêt pour GitHub Pages.

## Deploy on GitHub Pages / Déployer sur GitHub Pages

1. Create a new **public** repository on GitHub (e.g. `creperie-village-lunaire`).
2. From this folder, push the files:
   ```bash
   git init
   git add .
   git commit -m "Site vitrine — Crêperie Village Lunaire"
   git branch -M main
   git remote add origin https://github.com/YOUR-USERNAME/creperie-village-lunaire.git
   git push -u origin main
   ```
3. On GitHub: **Settings → Pages → Build and deployment**
   - Source: **Deploy from a branch**
   - Branch: **main** / folder **/(root)** → **Save**
4. Wait ~1 minute. The site goes live at:
   `https://YOUR-USERNAME.github.io/creperie-village-lunaire/`

Every future `git push` to `main` redeploys automatically.

## Features / Caractéristiques

- **FR/EN language toggle** at the top right — switches all text, the page
  title and meta description instantly. French loads by default.
- **Precise Google Map** — the embed targets the restaurant's Google
  Business listing (name + address), not just the street.
- Responsive (mobile → desktop), keyboard accessible,
  `prefers-reduced-motion` respected.
- Fonts: Prata (headings) + Karla (text) via Google Fonts.
- `.nojekyll` included so GitHub Pages serves files as-is.

## Before showing the owner / Avant la présentation

- **Menu & prices are indicative** (drawn from public reviews/Uber Eats) —
  confirm the real menu with the owner.
- Replace SVG illustrations with real photos of the crêpes and the shop.
- Add the exact DoorDash / Uber Eats store links and social media accounts.

## Files / Fichiers

| File        | Purpose                                      |
|-------------|----------------------------------------------|
| `index.html`| The whole site (HTML + CSS + JS inline)      |
| `.nojekyll` | Tells GitHub Pages to skip Jekyll processing |
| `.gitignore`| Keeps OS junk files out of the repo          |
