# Mechanistic Interpretability: interactive illustrations

One page with four interactive tabs:

1. **Mechanistic interpretability**: a toy cat-vs-car network, tracing its computation, causal experiments (ablation, patching), then the same method in GPT-2 small (indirect object identification).
2. **Polysemantic neurons and superposition**: an interactive superposition diagram.
3. **Sparse autoencoders**: the solution to superposition.
4. **AI alignment**: why interpretability matters.

Deep links: `#mi`, `#superposition`, `#sae`, `#alignment`.

It is a single static file (`index.html`): plain HTML, CSS and JavaScript, no build step and no dependencies. The only external resource is Google Fonts, loaded by the browser.

## Run locally

Option 1: double-click `index.html` (needs an internet connection only for the fonts).

Option 2: serve the folder:

```bash
python3 -m http.server 8000
```

Then open <http://localhost:8000/>, or a tab directly, for example <http://localhost:8000/#sae>.

## Deploy on Vercel

1. Go to <https://vercel.com/new> and import this repository.
2. Set **Production Branch** (Settings, Git) to `illustrations`, or deploy this branch as a preview.
3. Framework Preset: **Other**. Leave the build command and output directory empty. Click **Deploy**.

Or with the CLI, from this branch:

```bash
npm i -g vercel
vercel --prod
```

## Notes

The toy-model numbers are computed in the page from the weights defined in its script. Diagrams marked "schematic" or "illustration" are not measured results; items marked "published" cite the literature (Olah et al. 2020; Elhage et al. 2022; Wang et al. 2022; Bricken et al. 2023; Templeton et al. 2024).
