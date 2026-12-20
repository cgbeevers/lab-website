# URI Digital Mental Health Lab website

This is the source for the lab website, built with [Quarto](https://quarto.org).
Each page is a plain text file (`.qmd`) written in Markdown. When anything is
pushed to the `main` branch, GitHub rebuilds the site and publishes it to
GitHub Pages automatically, so nobody needs Quarto installed to make edits.

## One-time setup on GitHub

1. Create a new repository on GitHub (for example `lab-website`) and upload
   everything in this folder, including the hidden `.github` folder.
   The easiest way to keep the hidden folder is to use GitHub Desktop or
   `git push` instead of drag-and-drop in the browser.
2. In the repository, go to **Settings › Pages** and set **Source** to
   **GitHub Actions**.
3. Go to the **Actions** tab. The "Publish site" workflow runs on every push.
   After it finishes (about two minutes), the site is live at
   `https://<your-username>.github.io/<repository-name>/`.

To use a custom address such as a URI subdomain, add it under
**Settings › Pages › Custom domain** and ask URI IT to point the domain to GitHub.

## Where things live

| File | Page |
|---|---|
| `index.qmd` | Home page (hero, research summary, latest news) |
| `research.qmd` | Research areas and key papers |
| `people.qmd` | PI, students, postdocs, RAs, alumni |
| `publications.qmd` | Publication list, grouped by year |
| `resources.qmd` | Measures and materials others can use (for example the DAS-SF) |
| `participate.qmd` | Studies that are recruiting |
| `join.qmd` | Information for prospective students and RAs, plus contact details |
| `news/` | One file per news item; they appear on the News page and home page |
| `images/` | Headshots and other pictures |
| `_quarto.yml` | Site title, menu and footer |
| `theme.scss`, `styles.css` | Colors, fonts and layout |

## Common edits

**Add a news item:** copy `news/2026-10-02-joins-uri.qmd`, rename it with the
new date, and change the title, date, description and text.

**Add a paper:** open `publications.qmd` and copy one line under the right year.
Put lab members' names in `**bold**`.

**Add a lab member:** open `people.qmd` and copy the template block in the
comments under the right section. Add their photo to `images/`.

**List a study:** open `participate.qmd` and replace the "No studies are
recruiting right now" box with the template in the comments.

## Previewing locally (optional)

Install Quarto, then run `quarto preview` in this folder to see changes in your
browser before pushing.
