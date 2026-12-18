# wleejin.github.io

Source for <https://wleejin.github.io>. The site is built with [Quarto](https://quarto.org) and published by GitHub Actions each time you commit to `master` (takes 1–2 minutes).

## Editing on github.com

| To | Edit |
|---|---|
| Change the bio | `index.qmd` |
| Add a paper | `research/index.qmd`: copy a `::: {.paper}` block |
| Add a course | `teaching/index.qmd`: copy a line |
| Add a code project | `code/index.qmd`: copy an item |
| Add a PDF | Open `files/`, then **Add file → Upload files**. Link it as `/files/name.pdf` |
| Update the CV | Upload a new `files/wlee_cv.pdf` with the same name |
| Change the menu or footer | `_quarto.yml` |
| Change colors or fonts | `styles/light.scss`, `styles/dark.scss`, `styles/site.scss` |

## Checking a change

Open the **Actions** tab. A green check next to "Publish website" means the change is live. A red cross means the build failed; the previous version of the site stays online, and the log shows the line to fix.

## Previewing on your computer (optional)

Install Quarto from <https://quarto.org/docs/get-started/>, then run `quarto preview` in this folder.
