# [`dsitR`](https://github.com/cwendorf/dsitR/)

## Dynamic Social Impact Simulator

Dynamic Social Impact Theory (DSIT) describes how people influence and are influenced by their social surroundings over time. `dsitR` simulates this process with agents holding multidimensional opinions and interacting through customizable neighborhoods.

- [Overview](#overview)
- [Installation](#installation)
- [Usage](#usage)
- [Citation](#citation)

---

### Overview

`dsitR` is an R package for simulating Dynamic Social Impact Theory (DSIT). It models agents with multi-dimensional opinions who influence each other through customizable neighborhoods. The package includes modular tools for simulation, metrics, and visualization of cultural dynamics over time.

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

### Usage

This package includes the following documentation:

- [Reference](./reference/README.md): Documentation for all exported functions, including usauge, arguments, and return values.
- [Articles](./articles/README.md): The theoretical background for simulating influence networks, along with simple and advanced examples.

### Citation

Wendorf, C. A. (2025). *dsitR: Dynamic social impact simulator* [R Package]. [https://github.com/cwendorf/dsitR](https://github.com/cwendorf/dsitR)
