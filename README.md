# 912 312 Information Technology for Hotel Management — lecture slides

HTML slides that run in the browser. They are hosted with GitHub Pages and styled to match the Chula Beamer theme (`chulatheme-lecture.sty`).

```
index.html                       course homepage (chapter cards)
ch01-digital-transformation.html Chapter 1 slides
ch02-ai-transformation.html      Chapter 2 slides
ch03-ethics-cybersecurity.html   Chapter 3 slides
ch04-databases.html              Chapter 4 slides
ch06-internet-of-things.html     Chapter 6 slides
chapter-template.html            copy this to start a new chapter
assets/css/theme.css             the ONE shared theme (colours, layouts, components)
assets/js/slides.js              slide engine (navigation, steps, footer, dividers)
assets/js/icons.js               shared line icons:  <i data-icon="camera"></i>
pdf/                             ready-made PDFs for students
make-pdf.sh                      rebuilds the PDFs with headless Chrome
```

## Present
Open a chapter, press **F** for fullscreen, then use these keys:

| Key | Action |
|---|---|
| → or Space | next step |
| ← | previous step |
| O | overview of all slides |
| N | speaker notes |
| P | print or save as PDF |
| H | back to the course homepage |

To link straight to a slide, add `#12` to the end of the URL.

## Add a chapter
1. Copy `chapter-template.html` to `chNN-short-name.html`. Change the `<title>`, `data-footer` and `data-pdf`.
2. Write the slides using the shared classes. Do not add per-chapter CSS, so every chapter stays consistent.
   - **Slides:** each slide is `<section class="slide">`. A section divider is `<section class="slide divider" data-title="…">`; its roadmap is generated automatically.
   - **Step-by-step reveal:** add `class="fragment"` to an element. Add `data-step="n"` to group elements into the same step.
   - **Building blocks:** `cols`, `card`, `block` (with `alert`, `example` or `info`), `pill`, `node` (with `hero`, `blue`, `green`, `yellow` or `red`), `flow` and `arrow`, `think`, `poll` with `options` (mark the answer `li.correct.fragment`), `timer`, `steps`.
3. In `index.html`, change the chapter's card from "coming soon" to the available style, with links to the slides and the PDF.
4. Run `./make-pdf.sh chNN-short-name` to create the PDF.

## Publish on GitHub Pages
```bash
cd htm-it-class
git init && git add . && git commit -m "Course slides"
git branch -M main
git remote add origin https://github.com/ploy-np/htm-it-class.git
git push -u origin main
```
On GitHub, go to **Settings → Pages → Build and deployment → Deploy from a branch → `main` / root**. The site will be at `https://ploy-np.github.io/htm-it-class/`.
