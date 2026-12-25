# Diona Gërxhaliu — Portfolio

Personal portfolio website, live at **https://dionagerxhaliu.online**.

Static HTML, CSS and JavaScript. No frameworks, no build step, no paid services.

## Project structure

```
portfolio/
├── index.html          # All sections and content
├── css/
│   └── styles.css      # Theme, layout, animations, responsive rules
├── js/
│   └── main.js         # Mobile menu, header state, reveal animations
├── assets/
│   ├── favicon.svg     # Tab icon
│   └── cv.pdf          # CV (add this file before publishing; see below)
├── CNAME               # Custom domain for GitHub Pages
├── .nojekyll           # Tells GitHub Pages to serve files as-is
└── README.md
```

## Run locally

Open `index.html` in a browser, or serve the folder:

```bash
python3 -m http.server 8000
```

Then open http://localhost:8000.

## Update content

- **Projects:** each project is a `<article class="project-card">` inside `#projects` in `index.html`. Copy an existing card to add one.
- **Skills:** the chips inside `#skills`.
- **CV:** replace `assets/cv.pdf` with the new file, keeping the same name.
- **Colors and fonts:** the variables at the top of `css/styles.css`.

## Publish with GitHub Pages

1. Create a public repository on GitHub named `portfolio` (owner: `Diona-coder1`).
2. Put these files in the repository root and push them to the `main` branch.
3. In the repository, go to **Settings → Pages**.
   - **Build and deployment → Source:** *Deploy from a branch*.
   - **Branch:** `main`, folder `/ (root)`. Save.
4. Under **Custom domain**, enter `dionagerxhaliu.online` and save. The `CNAME` file in the repository keeps this value.
5. After DNS is correct (see below), tick **Enforce HTTPS**.

## DNS records at Porkbun

In Porkbun: **Domain Management → dionagerxhaliu.online → DNS**. Add these records:

| Type  | Host | Answer / Value              |
|-------|------|-----------------------------|
| A     | *(blank)* | 185.199.108.153       |
| A     | *(blank)* | 185.199.109.153       |
| A     | *(blank)* | 185.199.110.153       |
| A     | *(blank)* | 185.199.111.153       |
| CNAME | www  | Diona-coder1.github.io      |

DNS changes can take from a few minutes up to 48 hours to spread.

Check them with:

```bash
dig +short dionagerxhaliu.online
dig +short www.dionagerxhaliu.online
```

## Accessibility and quality

- Semantic landmarks, a skip link and keyboard-operable navigation with visible focus.
- Respects `prefers-reduced-motion`.
- Responsive from 320 px to desktop widths, with no horizontal overflow.
- Works without JavaScript: all content is visible; only the reveal animations and mobile menu need it.
