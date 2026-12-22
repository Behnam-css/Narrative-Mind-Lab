# LLM Cognition Lab — website

A responsive single-page website for the **LLM Cognition Lab**, based at **NBIC · University of Tehran**. The visual direction is an editorial, minimalist academic profile inspired by the clarity and restraint of [momen-nejad.org](https://www.momen-nejad.org/) without copying its content or assets.

## Contents

```text
LLM-Cognition-Lab/
├── index.html
├── README.md
├── .nojekyll
└── assets/
    ├── favicon.svg
    ├── og-card.svg
    ├── site.js
    └── styles.css
```

## Preview locally

Open `index.html` in a browser, or run a local server from this directory:

```bash
python -m http.server 8000
```

Then visit http://localhost:8000.

## GitHub Pages publication

The complete website source is uploaded to the existing public repository `Behnam-css/Narrative-Mind-Lab` in the `LLM-Cognition-Lab/` subdirectory. This keeps your existing Narrative Mind Lab website intact.

The intended site address is:

**https://behnam-css.github.io/Narrative-Mind-Lab/LLM-Cognition-Lab/**

Because the companion site already uses GitHub Pages, the new subfolder should be served as part of the same project site. Check **Repository → Settings → Pages** and confirm that the source remains `main` / root. No build step or backend is required.

To maintain the existing project-site URL, keep `LLM-Cognition-Lab/` as a subfolder. To publish it as a standalone URL such as `https://behnam-css.github.io/LLM-Cognition-Lab/`, create a separate repository named `LLM-Cognition-Lab` and place these files at its root.

## Before treating this as the official lab page

- Confirm that **NBIC** is the preferred public affiliation wording and whether the lab should be called a formal institutional lab or a research group based at NBIC.
- Confirm the exact preferred wording for the previous postdoctoral appointment.
- Add verified publication records, projects, and team members as appropriate. The site links to Google Scholar rather than inventing citation metadata.
- The public contact email shown on the linked Narrative Mind Lab page has been included; change it if you prefer a different contact address.
- Replace the initials panel with a portrait and official institutional logo only if you wish; the current initials are an intentional placeholder, not an inferred photograph or official logo.

## Accessibility and implementation

Semantic HTML, responsive CSS, plain JavaScript, custom vector artwork, keyboard-operable mobile navigation, a skip link, reduced-motion support, and no analytics or tracking scripts. Google Fonts are requested remotely with system-font fallbacks.
