# LLM Cognition Lab — website

A responsive single-page website for the **LLM Cognition Lab**, based at **NBIC · University of Tehran**. The visual direction is an editorial, minimalist academic profile inspired by the clarity and restraint of [momen-nejad.org](https://www.momen-nejad.org/) without copying its content or assets.

## Contents
- `index.html` — homepage, research programmes, approach, researcher profile, links, and contact.
- `assets/styles.css` — responsive styling and visual system.
- `assets/site.js` — mobile navigation, accessibility support, and dynamic footer year.
- `assets/favicon.svg` — custom icon.
- `assets/og-card.svg` — social-sharing preview image.
- `.nojekyll` — GitHub Pages configuration helper.

## Preview locally
Open `index.html` in a browser, or run:
```bash
python -m http.server 8000
```
Then visit http://localhost:8000.

## Publish
This folder is placed inside the existing public repository `Behnam-css/Narrative-Mind-Lab`, so it can be published as a subpath without changing the current companion website.

1. In GitHub, open **Behnam-css/Narrative-Mind-Lab → Settings → Pages**.
2. Confirm GitHub Pages is enabled and deployed from the `main` branch using the repository root.
3. The lab site will be available at:

   https://behnam-css.github.io/Narrative-Mind-Lab/LLM-Cognition-Lab/

No build step, package manager, or backend is required. Keep the `assets` folder beside `index.html`.

## Before treating this as the official lab page
- Confirm that **NBIC** is the preferred public affiliation wording and whether the lab should be called a formal institutional lab or a research group based at NBIC.
- Confirm the exact preferred wording for the previous postdoctoral appointment.
- Add verified publication records, projects, and team members as appropriate. The site links to Google Scholar instead of inventing citation metadata.
- Add an institutional email address only when you have a public address you want displayed.
- Replace the initials panel with a portrait and official institutional logo only if you wish; the current initials are an intentional placeholder, not an inferred photograph or official logo.

## Implementation
Semantic HTML, responsive CSS, plain JavaScript, vector artwork, keyboard-operable navigation, a skip link, reduced-motion support, and no analytics or tracking scripts. Google Fonts are requested remotely with system-font fallbacks.
