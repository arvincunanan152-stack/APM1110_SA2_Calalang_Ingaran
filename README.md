# APM1110 Summative Assessment 2

Analysis of the UCI Abalone dataset (probability distributions, joint/conditional distributions, independence, and limit theorems) using R Markdown.

**Authors:** Lord Arvin C. Ingaran and Jhan Cazhandra D. Calalang

## Files

| File | Description |
|:--|:--|
| `APM1110_SA2_Calalang_Ingaran.Rmd` | Report and R code |
| `APM1110_SA2_Calalang_Ingaran.pdf` | Knitted PDF report |
| `abalone.data` | Dataset ([UCI Abalone](https://archive.ics.uci.edu/dataset/1/abalone)) |

## How to run

1. Put both files in the same folder.
2. Open the `.Rmd` file in RStudio.
3. Click **Knit** to PDF (or run `rmarkdown::render("APM1110_SA2_Calalang_Ingaran.Rmd")`).

## Requirements

- R and RStudio
- `knitr` and `rmarkdown` packages: `install.packages(c("knitr", "rmarkdown"))`
- A LaTeX installation for PDF output, such as TinyTeX: `tinytex::install_tinytex()`

All simulations use `set.seed(1110)`, so results are reproducible.

## Dataset citation

Nash, W., Sellers, T., Talbot, S., Cawthorn, A., & Ford, W. (1995). *Abalone* [Dataset]. UCI Machine Learning Repository. https://doi.org/10.24432/C55C7W
