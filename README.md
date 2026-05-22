# Screenprinting Portfolio

A single-page portfolio of screenprinting work by Lasya Josyula, organized into four sections:

- **CMYK Process** — full-color images built from four ink layers (cyan, magenta, yellow, black).
- **Family Portrait** — multi-layer portraits translated from family photographs.
- **Abstraction** — prints working through shape, color block, and registration shift.
- **Intro Works** — foundational works lists (embedded PDFs).

## Structure

```
.
├── index.html
└── assets/
    ├── cmyk/         CMYK process images
    ├── family/       family portrait finals
    ├── abstraction/  abstraction prints
    └── docs/         intro works PDFs
```

## Viewing locally

Open `index.html` directly in a browser, or serve the folder:

```
python3 -m http.server
```

then visit http://localhost:8000.

## Deploying with GitHub Pages

1. Push this repository to GitHub.
2. In **Settings → Pages**, set the source to your branch (e.g. `main`) and the `/root` folder.
3. The site goes live at `https://<username>.github.io/<repo>/`.
