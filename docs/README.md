# [`dsitR`](https://github.com/cwendorf/dsitR/)

## Dynamic Social Impact Simulator

### Overview

`dsitR` is an R package for simulating Dynamic Social Impact Theory (DSIT). It models agents with multi-dimensional opinions who influence each other through customizable neighborhoods. The package includes modular tools for simulation, metrics, and visualization of cultural dynamics over time.

![Advanced Network](./articles/figures/advanced-network-1.png)

### Installation

This package is not currently available on CRAN. It can be installed directly from GitHub:

``` r
if (!requireNamespace("remotes", quietly = TRUE)) install.packages("remotes")
remotes::install_github("cwendorf/dsitrR")
library(dsitR)
```

If you prefer not to install the package, you can load the current functions directly:

``` r
source("https://raw.githubusercontent.com/cwendorf/dsitR/main/source-dsitR.R")
```

### Citation

Wendorf, C. A. (2025). *dsitR: Dynamic social impact simulator* [R Package]. [https://github.com/cwendorf/dsitR](https://github.com/cwendorf/dsitR)
