This repository contains my lecture notes for an *Introduction to Macroeconomics* course.

Read the notes online: https://udayanroy62.github.io/intromacro/

### How the book is built

The book is made with [Quarto](https://quarto.org), which comes with recent versions of R Studio.

1. Edit the `.qmd` files. The order of the chapters is set in `_quarto.yml`.
2. Build the book: in R Studio, use **Build > Render Book**, or type `quarto render` in the Terminal.
3. Open `docs/index.html` to look at the result.
4. If it looks good, commit and push all changed files to GitHub. GitHub Pages serves the `docs` folder.

### Numbers from FRED

`natincome.qmd` downloads the latest US GDP and population figures from FRED if the `fredr` package and a FRED API key are set up. Otherwise it uses the numbers saved in `data/fred-gdp.csv`.
