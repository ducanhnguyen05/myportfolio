# Duc Anh Nguyen — Portfolio (single-file version)

The whole website is **one file, `index.html`**. There is no build step, no `npm install` and no framework.
Edit the file, save it and open it in a browser.

```
index.html      the whole site: styles, homepage, every case study and the small scripts
images/         screenshots, one folder per project (bim/, nosql/, rfid/)
fonts/          the three fonts the site uses (Bricolage Grotesque, Instrument Sans, IBM Plex Mono)
cv/             optional public CV (PDF)
favicon.svg     browser tab icon
```

## Preview on your computer

Double-click `index.html`, or open it in any browser. Everything works from the file, including the case
studies and click-to-enlarge screenshots.

## How the file is organised

Search `index.html` for these capital headings (Ctrl+F / Cmd+F):

| Heading in the file           | What it contains                                                    |
| ----------------------------- | ------------------------------------------------------------------- |
| `<style>` (top of the file)   | colours, fonts, layout. Brand colours are `--navy`, `--paper` and `--lime` in `:root` |
| `HEADER / NAVIGATION`         | the top menu                                                        |
| `HOMEPAGE`                    | `ABOUT`, `EXPERIENCE`, `PROJECTS`, `SKILLS`, `CONTACT`              |
| `CASE STUDY: <title>`         | one block per project page                                          |
| `FOOTER`, `SCRIPTS`           | footer links; the click-to-enlarge script                           |

Each case study is an `<article class="case-study case" id="...">`. It stays hidden until the address ends
with its id, for example `index.html#rfid-lab-management`. So any link with `href="#rfid-lab-management"`
opens that page, and the homepage hides while it is open. The ids are:

`nosql-grading-system`, `rfid-lab-management`, `ai-driven-bim-management`, `geant4-xrf-simulation`.

## Colours and the hero

- **Colours:** `:root` near the top of `<style>` defines the three brand colours (`--navy` #0B3048,
  `--paper` #F2F0E9, `--lime` #B9F12F) and the roles built from them (`--color-text`, `--color-surface`…).
  The whole page stays navy; lime highlights the project tags, status badges, links and contact buttons.
- **Hero:** the island is an inline SVG under `ABOUT` (`<div class="hero__scene">`). Each drifting cloud is one
  `<svg class="cloud" style="--x: …; --y: …; --w: …; --o: …; --d: …">` line: `--x`/`--y` position, `--w` width,
  `--o` opacity, `--d` how long one crossing takes. Motion stops when the hero is off-screen and is switched off
  for visitors who ask their system for reduced motion.

## Images

All screenshots are in `images/<project>/`:

- `images/nosql/` — 4 historical (2025) before/after screenshots and 3 V3 Moodle test screenshots
- `images/rfid/` — 7 RFID screenshots
- `images/bim/` — 2 original team-prototype screenshots and 8 BIM v0.5.0 screenshots (synthetic Riverside Clinic demo project)

### Replace a screenshot

1. Save the new picture **with exactly the same file name** in the same folder, replacing the old one.
2. If the new picture has a different size, update its `width="…"` and `height="…"` in `index.html`
   (search the file name to find it). Use the picture's real pixel size; your file browser shows it in the
   file's details. The numbers keep the page from jumping while the image loads.

### Add a screenshot

1. Put the file in the project's folder, for example `images/rfid/rfid-new-screen.webp`. WebP, PNG and JPG
   all work. Keep it under about 300 KB (export as WebP, around 1600 px wide).
2. In `index.html`, find the case study and paste this where the picture should appear, then change the
   four marked parts:

```html
<figure class="shot">
  <a class="shot__link" data-lightbox href="images/rfid/rfid-new-screen.webp"
     data-caption="CAPTION shown when the picture is enlarged">
    <img src="images/rfid/rfid-new-screen.webp" width="1600" height="900" loading="lazy" decoding="async"
         alt="DESCRIPTION of what the picture shows, for screen readers" />
  </a>
  <figcaption class="shot__caption">CAPTION shown under the picture</figcaption>
</figure>
```

- `width` / `height`: the picture's real pixel size.
- Clicking the picture opens it large; that comes from `data-lightbox`.

**Two pictures side by side:** put both `<figure>` blocks inside

```html
<div class="shots__row shots__row--ratio" style="--cols: 1.78fr 1.78fr">
  …first figure…
  …second figure…
</div>
```

Each number in `--cols` is that picture's width ÷ height (1600 × 900 → `1.78fr`), so both pictures get the
same height. On phones they stack automatically.

### Before you publish a screenshot

Everything in `images/` is public. Before adding one, cover or crop out IP and MAC addresses, tag IDs,
usernames, emails, passwords or tokens, database table names, and private customer building models.
Remove location data by exporting the picture again (for example as WebP).

## Other common edits

- **Text:** search for the sentence and change it.
- **Skills:** under `SKILLS`, each category is a `skills__group`. Add a skill with
  `<li class="skills__tag">New skill</li>`.
- **Project card:** under `PROJECTS`, each card is an `<article class="project-card">`. Their order on
  the page is the order in the file.
- **New case study:** copy a whole `CASE STUDY` `<article>…</article>` block, give it a new `id`, and link
  to it from its card with `href="#the-new-id"`. Ids inside the block must be unique, so start them
  with the new project id.
- **CV:** put an approved PDF in `cv/` named `duc-anh-nguyen-cv.pdf`, then in `CONTACT` remove the
  comment marks around the "Download CV" line.

## Publishing

- **GitHub Pages:** the workflow in `.github/workflows/deploy.yml` uploads the files as they are on every
  push to `main`. It can also be run by hand on another branch from **Actions → Deploy to GitHub Pages →
  Run workflow**, if that branch is allowed in **Settings → Environments → github-pages**.
- **Netlify:** `netlify.toml` publishes the folder as it is, with no build command.

All links are relative, so the site works at `https://ducanhnguyen05.netlify.app/` and at
`https://ducanhnguyen05.github.io/duc-anh-portfolio/` alike.
