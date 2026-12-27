# 912 312 Information Technology for Hotel Management — lecture slides

HTML slides that run in the browser. They are hosted with GitHub Pages and styled to match the Chula Beamer theme (`chulatheme-lecture.sty`).

```
index.html                       course homepage (chapter cards)
ch01-digital-transformation.html Chapter 1 slides
ch02-ai-transformation.html      Chapter 2 slides
ch03-ethics-cybersecurity.html   Chapter 3 slides
ch04-databases.html              Chapter 4 slides
ch06-internet-of-things.html     Chapter 6 slides
project1.html                    Project 1 brief (app pitch, Ch 1–4)
project1-demo.html               Project 1 live demo slides (build a first page with AI)
chapter-template.html            copy this to start a new chapter
assets/css/theme.css             the ONE shared theme (colours, layouts, components)
assets/js/slides.js              slide engine (navigation, steps, footer, dividers)
assets/js/icons.js               shared line icons:  <i data-icon="camera"></i>
pdf/                             ready-made PDFs for students
tools/split_notes.py             moves speaker notes into the private speaker-notes/ folder
make-pdf.sh                      rebuilds the PDFs with headless Chrome
```

## Present
Open a chapter, press **F** for fullscreen, then use these keys:

| Key | Action |
|---|---|
| → or Space | next step |
| ← | previous step |
| O | overview of all slides |
| N | speaker notes (only in the teacher's local copy, see below) |
| P | print or save as PDF |
| H | back to the course homepage |

To link straight to a slide, add `#12` to the end of the URL.

## Speaker notes are private
The notes are not in the public slides. They live in `speaker-notes/<deck>.js`, which git ignores, so they never reach GitHub or the class site. **N** works only when you open a deck from the folder on the teacher's computer; on the public site there are no notes and no notes button.

- **Change a note:** edit `speaker-notes/<deck>.js`. The key (`n012`) matches `data-note="n012"` on the slide.
- **Add notes to a new slide:** write `<aside class="notes">…</aside>` in the slide, then run `python3 tools/split_notes.py` before committing. It moves the note to the private file.
- **Never** use `git add -f` on `speaker-notes/`. A pre-commit hook on the teacher's computer blocks notes from being committed. A new clone does not have the hook or the notes.
- Git does not back the notes up. The only copies are on the teacher's computer and wherever odrive syncs them.

## Add a chapter
1. Copy `chapter-template.html` to `chNN-short-name.html`. Change the `<title>`, `data-footer` and `data-pdf`.
2. Write the slides using the shared classes. Do not add per-chapter CSS, so every chapter stays consistent.
   - **Slides:** each slide is `<section class="slide">`. A section divider is `<section class="slide divider" data-title="…">`; its roadmap is generated automatically.
   - **Step-by-step reveal:** add `class="fragment"` to an element. Add `data-step="n"` to group elements into the same step.
   - **Building blocks:** `cols`, `card`, `block` (with `alert`, `example` or `info`), `pill`, `node` (with `hero`, `blue`, `green`, `yellow` or `red`), `flow` and `arrow`, `think`, `poll` with `options` (mark the answer `li.correct.fragment`), `timer`, `steps`.
3. End the chapter with Key takeaways → **Group activity** (3 slides: the task and how it runs, the 7 group scenarios in `cols c4` cards (in Ch 3, groups choose their own case, so this slide has the rules instead), and the rubric in `table.dt full lg`) → References → Coming up. Groups of 3 present for 10 min (6 + 4 Q&A) in the afternoon. Copy the pattern from any chapter; Ch 7 (Vibe Coding) has no group activity.
4. In `index.html`, change the chapter's card from "coming soon" to the available style, with links to the slides and the PDF.
5. Run `./make-pdf.sh chNN-short-name` to create the PDF.

## Publish on GitHub Pages
```bash
cd htm-it-class
git init && git add . && git commit -m "Course slides"
git branch -M main
git remote add origin https://github.com/ploy-np/htm-it-class.git
git push -u origin main
```
On GitHub, go to **Settings → Pages → Build and deployment → Deploy from a branch → `main` / root**. The site will be at `https://ploy-np.github.io/htm-it-class/`.
