# Inside the Black Box: Mechanistic Interpretability presentation

A full-screen, keyboard-driven presentation (25 slides) that opens with a zoom into the "black box" and covers: Part 1 mechanistic interpretability, Part 2 polysemantic neurons and superposition, Part 3 sparse autoencoders, Part 4 AI alignment.

It is a single static file (`index.html`): plain HTML, CSS and JavaScript, no build step and no dependencies. The only external resource is Google Fonts, loaded by the browser.

## Run locally

Option 1: double-click `index.html` (needs an internet connection only for the fonts).

Option 2: serve the folder:

```bash
python3 -m http.server 8000
```

Then open <http://localhost:8000/>.

## Controls

| Action | Keys |
|---|---|
| Next slide / next step | `→`, `↓`, `Space`, `Enter`, `Page Down` |
| Previous | `←`, `↑`, `Backspace`, `Page Up` |
| First / last slide | `Home` / `End` |
| Full screen | `F` or the full-screen button |

Use a recent Chrome, Edge, Firefox or Safari.

## Deploy on Vercel

1. Go to <https://vercel.com/new> and import this repository.
2. Set **Production Branch** (Settings, Git) to `presentation`, or deploy this branch as a preview.
3. Framework Preset: **Other**. Leave the build command and output directory empty. Click **Deploy**.

Or with the CLI, from this branch:

```bash
npm i -g vercel
vercel --prod
```

## Notes

Slides marked "illustration" or "schematic" are not measured results; items marked "published" cite the literature (Olah et al. 2020; Elhage et al. 2022; Wang et al. 2022; Bricken et al. 2023; Templeton et al. 2024).
