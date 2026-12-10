# Code complexity

Test coverage shows which lines run during the tests. It doesn’t show
where the code is hardest to read and change.
[`glockr::glockr_report()`](https://mjfrigaard.github.io/glockr/) fills
that gap: it counts the lines, comments, and cyclomatic complexity of
each source file with [scc](https://github.com/boyter/scc), then checks
which functions are named in `tests/`.

``` r

report <- glockr::glockr_report(rprojroot::find_package_root_file())
```

## Metrics and thresholds

The table below compares each metric to the threshold that raises a
flag.

| Metric                   | Value             | Flag when        |
|:-------------------------|:------------------|:-----------------|
| Source files             | 13                |                  |
| Source lines of code     | 206               |                  |
| Comment %                | 131               | \< 15            |
| Test:Code                | 1.53              | \< 0.5           |
| Untested functions       | 8/17              | \> 30%           |
| Complexity per 100 SLOC  | 1.9               |                  |
| Top 20% complexity share | 100%              |                  |
| Most complex file        | `selectVar.R` (2) | complexity \> 60 |
| Files over 300 SLOC      | 0                 | \> 0             |
| DRYness                  | 0.69              | \< 0.6           |

Flags: untested functions.

## Most complex files

The table below lists the ten source files with the highest cyclomatic
complexity (the number of independent paths through the code). A short
file near the top is dense; a long one is a candidate to split.

| File               | Code | Comments | Complexity | DRYness |
|:-------------------|-----:|---------:|-----------:|--------:|
| selectVar.R        |   28 |       38 |          2 |    0.67 |
| dataset.R          |   16 |       27 |          1 |    0.62 |
| utils.R            |    6 |       20 |          1 |    0.64 |
| selectDataVarApp.R |   49 |       50 |          0 |    0.52 |
| histogramApp.R     |   25 |       17 |          0 |    0.84 |
| selectVarApp.R     |   19 |       16 |          0 |    0.78 |
| datasetApp.R       |   17 |       18 |          0 |    0.82 |
| selectDataVar.R    |   13 |       24 |          0 |    0.56 |
| histogramServer.R  |   13 |       13 |          0 |    0.79 |
| histogramOutput.R  |   13 |       12 |          0 |    0.88 |

## Untested functions

Any function or R6 class whose name never appears in a file under
`tests/` is listed below.

- `selectDataVarUI`
- `selectVarInput`
- `datasetInput`
- `DataVarUI`
- `DataVarServer`
- `selectDataVarApp2`
- `histogramServer`
- `histogramOutput`

This list comes from a name match, not line coverage. A function called
only through another function is listed, and so is a Shiny module tested
with [`testServer()`](https://rdrr.io/pkg/shiny/man/testServer.html)
under a different name. Use `covr::package_coverage()` to measure line
coverage.

## Reproducing the report

To run the report yourself, install glockr from GitHub and point it at
the package root:

``` r

# install.packages("pak")
pak::pak("mjfrigaard/glockr")
glockr::glockr_report(".")
```

glockr needs `scc` on the `PATH`. If `scc` lives somewhere else, set
`options(glockr.scc_path = "/path/to/scc")`.
