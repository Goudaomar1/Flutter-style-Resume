# Omar Mahmoud Gouda — Interactive CV

The CV of **Omar Mahmoud Gouda, Flutter Developer (Android)**, built as a working Material You mobile app in a single self-contained `index.html` — no build step, no dependencies. A classic PDF résumé is included alongside it for portals and email attachments.

🔗 **Live:** https://goudaomar1.github.io/  ·  📄 **PDF:** [`Omar_Mahmoud_Gouda_Flutter_Developer_CV.pdf`](./Omar_Mahmoud_Gouda_Flutter_Developer_CV.pdf)  ·  💻 **GitHub:** https://github.com/Goudaomar1  ·  ✉️ goudaomar1@gmail.com

## What's in the repo

| File | What it is |
|---|---|
| `index.html` | The whole interactive CV — markup, styles and script in one file |
| `Omar_Mahmoud_Gouda_Flutter_Developer_CV.pdf` | The classic 2-page PDF résumé |
| `README.md` | This file |

## How the CV works

Open it on a phone — or on a desktop, where it appears inside a phone frame with shortcuts on either side — and it behaves like a real app:

- **Four tabs** (Home · Work · Skills · Contact) with a bottom navigation bar and a top bar that collapses as you scroll.
- **Work tab** — every shipped app is a card that opens a case-study screen (impact, what I built, problem, approach, stack) and links straight to its Google Play listing; the experience timeline and education follow.
- **Skills tab** — the stack grouped by concern (state, APIs, device features, quality, web, workflow, AI) plus a short "how I work".
- **Contact tab** — email, phone/WhatsApp, location, GitHub and the Play Store links, each with copy buttons.
- **Command palette** (`⌘K` / `Ctrl K`), **dark mode** (follows the system, toggle top-right), a live **theme-seed** colour picker that re-tones the whole palette, swipe-from-the-left-edge and browser back/forward to navigate.
- **Deep links** — `/#salaty`, `/#elme`, `/#aura`, `/#about`, `/#experience`, `/#skills`, `/#contact` open directly on that screen.
- **Save as PDF** — the button on the Contact and About screens (or `⌘P` / `Ctrl P`) opens the print dialog with a recruiter-ready 2-page A4 sheet: fixed page breaks, no browser headers or footers.
- **Works offline** — everything lives in the one file (only the Inter web font is fetched, with a system-font fallback). A plain-text version of the résumé is embedded for ATS parsers, and a no-JavaScript fallback is included.

## Run it locally

Double-click `index.html`, or serve the folder:

```bash
python3 -m http.server   # → http://localhost:8000
```

## Edit the content

Everything shown in the app comes from one object at the top of the `<script>` in `index.html`:

```js
const CV = { name, title, email, phone, links, profile, stats, skills,
             experience, projects, education, … };
```

Change a value there and every screen, the print sheet and the plain-text résumé update together. Commit, and GitHub Pages redeploys in about a minute.

## Deploy on GitHub Pages

1. Create a **public** repository named exactly `Goudaomar1.github.io`.
2. Push these three files.
3. **Settings → Pages → Build and deployment → Deploy from a branch → `main` / `(root)`**.
4. Live at https://goudaomar1.github.io/ within a minute or two.
