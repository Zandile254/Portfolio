# Portfolio

Personal portfolio of Lucy Anita Wamboi, live at **https://zandile254.github.io/Portfolio/**

Plain HTML, CSS and a little JavaScript. No build step: GitHub Pages serves the files exactly as they are on the `main` branch, and every change you commit goes live within a minute or two.

## Files

| Path | What it holds |
|---|---|
| `index.html` | All the text on the site. Each section is marked with a comment block, e.g. `<!-- EXPERIENCE -->`. |
| `styles.css` | Colours, fonts and layout. Colours are set once at the top under `:root`. Overall text size: `html { font-size: 87.5%; }` (raise for bigger, lower for smaller). |
| `main.js` | Mobile menu, gentle fade-ins and the footer year. The site works without it. |
| `cv/Lucy-Wamboi-CV.pdf` | The CV behind every "Download CV" button. |
| `cv/cv-source.html` | The editable source of that PDF. |
| `images/` | Your photo, project illustrations, EquipTrace image, share preview (`og-image.png`) and `social-lab/` photos. |
| `fonts/` | Self-hosted fonts (TeX Gyre Pagella for headings, Inter for text), so no Google Fonts are loaded. |
| `404.html` | Shown for broken links. |
| `favicon.svg` | Browser tab icon. |

## After changing styles.css or main.js

Browsers keep old copies of these files. In `index.html` (and `404.html` for the stylesheet), change the version number at the end of `styles.css?v=...` / `main.js?v=...` to today's date. That makes every visitor's browser fetch the new file.

## Editing text

Edit directly on github.com: open `index.html`, click the pencil icon, change the words between the tags, then **Commit changes**. Write `&amp;` for `&`.

- **Experience:** each role is a `<details class="role">` block. Copy one to add a role. Add `open` to the tag to show it expanded.
- **Achievements strip:** in SELECTED ACHIEVEMENTS, copy one `<li> … </li>`.
- **Skills:** in ABOUT, add or remove `<li>` items. No skill levels are shown, by design.

## Finishing a data project

In DATA PROJECTS, for the finished project:
1. Change `<p class="status status-progress">In progress</p>` to `<p class="status status-done">Completed</p>`.
2. Inside its "Case study outline", add `<dt>Findings</dt><dd>…</dd>`, `<dt>Business implications</dt><dd>…</dd>` and `<dt>Limitations</dt><dd>…</dd>`.
3. Replace the `publish-note` paragraph with a link, e.g. `<p><a href="https://github.com/Zandile254/your-repo">View on GitHub</a></p>`.
4. Optionally swap the illustration for a real screenshot in `images/`.

Only describe results the project actually produced, and never use confidential client data.

## Publishing an article

In WRITING & INSIGHTS, change a topic's label to `<p class="status status-done">Published · Month Year</p>` and wrap its title in a link, e.g. `<h3><a href="https://www.linkedin.com/pulse/...">Title</a></h3>`. Leave unpublished topics marked "Upcoming".

## Pictures

- **Your photo:** replace `images/lucy-wamboi.jpg` (portrait, roughly 5:6, under ~300 KB). Keep the same file name.
- **EquipTrace:** the current image is an illustration. To use a real screenshot, upload it (landscape, roughly 8:5) and change `src="images/equiptrace.svg"` in VENTURES.
- **Social Lab:** upload photos to `images/social-lab/`, then copy a `<figure> … </figure>` block and change the `src`, `alt` (a short description) and caption. Rows hold 3 photos. Remove camera/GPS data before uploading, and only post photos of people who are happy to appear online.

## Updating the CV

Edit `cv/cv-source.html`, open it in Chrome or Edge, print to PDF (A4, "Background graphics" on, margins: default) and upload the result as `cv/Lucy-Wamboi-CV.pdf`, replacing the old one. Keep the public CV free of phone numbers and referee contact details.

## Adding GitHub later

When your first project repository is public, add a GitHub link next to LinkedIn in the HERO (`hero-links`) and CONTACT (`contact-list`) sections.

## GitHub Pages settings

Settings → Pages → Source: **Deploy from a branch**, Branch: `main`, folder `/ (root)`. The repository must stay public for free hosting.
