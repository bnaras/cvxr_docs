# cvxr_docs

This is the source for the [CVXR website](https://cvxr.rbind.io)

## Packages needed to render the site

Besides `CVXR` and the solver packages (see
`examples/solvers/using-other-solvers.qmd`), the documents and Quarto's
`knitr` engine need the packages below, and `l1tf`, which is installed
from GitHub (`hadley/l1tf`).

```r
install.packages(c(
    "bcaboot", "cli", "dplyr", "expm", "fs", "ggforce", "ggplot2",
    "glmnet", "gridExtra", "here", "htmltools", "igraph", "isotone",
    "kableExtra", "knitr", "magrittr", "markovchain", "MASS", "Matrix",
    "nnls", "png", "profvis", "quantreg", "RColorBrewer", "rmarkdown",
    "survey", "survival", "testthat", "tibble", "tidyr"
))
```

`testthat` is needed only for a test render; see
`static/test_data/README.md`.
