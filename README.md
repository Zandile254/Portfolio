# Portfolio

Personal portfolio site of Lucy Anita Wamboi, live at **https://zandile254.github.io/Portfolio/**

Plain HTML and CSS with no build step: GitHub Pages serves the files exactly as they are in this repo.

## Files

| File | What it holds |
|---|---|
| `index.html` | All the text on the site. Each section is marked with a comment block, e.g. `<!-- EXPERIENCE -->`. |
| `styles.css` | Colours, fonts and layout. Colours are set once at the top under `:root`. |
| `cv/` | Your CV PDF goes here (see below). |
| `images/` | The four hero tile pictures, plus `images/social-lab/` for Social Lab photos. |

## Updating content

You can edit directly on github.com: open `index.html`, click the pencil icon, make the change, then click **Commit changes**. The live site updates within a minute or two.

- **Change text:** find the section's comment block in `index.html` and edit the words between the tags. Leave the tags (`<p>`, `<li>`, etc.) as they are.
- **Add a job:** in the EXPERIENCE section, copy a whole `<li class="timeline-item"> … </li>` block, paste it in the right place (newest first) and change the text.
- **Add an impact number:** in the KEY IMPACT NUMBERS section, copy one `<li> … </li>` tile.
- **Finish a project card:** in the PROJECTS section, change the label (`In progress` / `Coming soon`) and add a link, for example:
  `<a href="https://github.com/Zandile254/your-repo">View on GitHub</a>`
- **Update a skill level:** in the SKILLS section, change the text inside `<dd> … </dd>`.
- **Special characters:** write `&amp;` for `&` inside the HTML.

## Changing pictures

**Hero tiles** (Finance & Accounting, Forensic Analytics, Data Projects, Entrepreneurship): these are illustrations for now. To use a photo:
1. Upload it to the `images` folder (landscape, roughly 16:9, under ~500 KB), e.g. `finance.jpg`.
2. In the HERO section of `index.html`, change that tile's `src="images/tile-finance.svg"` to `src="images/finance.jpg"`.

**Social Lab photos:**
1. Upload your photos to `images/social-lab/`, e.g. `murder-mystery-1.jpg`.
2. In the VENTURES section, change each `src="images/social-lab/placeholder.svg"` to your file name, and update the `alt="..."` (a short description of the photo) and the caption under it.
3. For more photos, copy a whole `<figure> … </figure>` block.

Only use photos you have the right to publish, and ask people before posting pictures where they can be recognised.

## Adding your CV

1. Name the file `Lucy-Wamboi-CV.pdf`.
2. On github.com, open the `cv` folder → **Add file → Upload files** → drop the PDF → **Commit changes**.

The "View CV" button already points to `cv/Lucy-Wamboi-CV.pdf`. To use a different name, change the `href` of that button in the HERO section.
Use a public version of the CV: no phone number, referees, salary or visa details.

## Turning on GitHub Pages (one time)

1. Open https://github.com/Zandile254/Portfolio → **Settings** → **Pages** (left sidebar).
2. Under **Build and deployment**, set **Source** to **Deploy from a branch**.
3. Set **Branch** to `main` and the folder to `/ (root)`, then click **Save**.
4. Wait 1–2 minutes and refresh the page. The link https://zandile254.github.io/Portfolio/ appears at the top.

The repository must stay **public** for free GitHub Pages.

## Previewing locally (optional)

Open `index.html` in any browser by double-clicking it.
