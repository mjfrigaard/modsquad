# Code complexity

Test coverage shows which lines run during the tests. It doesn’t show
where the code is hardest to read and change.
[`glockr::glockr_report()`](https://mjfrigaard.github.io/glockr/) fills
that gap: it counts the lines, comments, and cyclomatic complexity of
each source file with [`scc`](https://github.com/boyter/scc), then
checks which functions are named in `tests/`.

``` r

report <- glockr::glockr_report("..")
report
#> <glockr_report> modsquad (R app-pkg)
#> Source:     13 files, 206 SLOC, 131% comments
#> Tests:      test:code 1.55, 8/17 functions never named in tests
#> Complexity: 1.9 per 100 SLOC; top 20% of files hold 100%
#> Hotspot:    selectVar.R (2)
#> DRYness:    0.69
#> Untested:   selectDataVarUI, selectVarInput, datasetInput, histogramServer, DataVarUI, DataVarServer, selectDataVarApp2, histogramOutput
#> Flags:      untested functions
```

## Metrics and thresholds

The table below compares each metric to the threshold that raises a
flag.

| Metric                   | Value             | Flag when        |
|:-------------------------|:------------------|:-----------------|
| Source files             | 13                |                  |
| Source lines of code     | 206               |                  |
| Comment %                | 131               | \< 15            |
| Test:Code                | 1.55              | \< 0.5           |
| Untested functions       | 8/17              | \> 30%           |
| Complexity per 100 SLOC  | 1.9               |                  |
| Top 20% complexity share | 100%              |                  |
| Most complex file        | `selectVar.R` (2) | complexity \> 60 |
| Files over 300 SLOC      | 0                 | \> 0             |
| DRYness                  | 0.69              | \< 0.6           |

Flags: untested functions.

## Most complex files

The table below lists the source files from the highest cyclomatic
complexity (the number of independent paths through the code) to the
lowest. `selectVar.R` sits near the top because it holds the
[`selectVarServer()`](https://mjfrigaard.github.io/modsquad/reference/selectVarServer.md)
module, which filters the data columns and only updates the choices when
the selected variable is still in the data.

| File | Code | Comments | Complexity | Complexity per 100 lines | DRYness |
|:---|---:|---:|---:|---:|---:|
| selectVar.R | 28 | 38 | 2 | 7.1 | 0.67 |
| dataset.R | 16 | 27 | 1 | 6.2 | 0.62 |
| utils.R | 6 | 20 | 1 | 16.7 | 0.64 |
| selectDataVarApp.R | 49 | 50 | 0 | 0.0 | 0.52 |
| histogramApp.R | 25 | 17 | 0 | 0.0 | 0.84 |
| selectVarApp.R | 19 | 16 | 0 | 0.0 | 0.78 |
| datasetApp.R | 17 | 18 | 0 | 0.0 | 0.82 |
| selectDataVar.R | 13 | 24 | 0 | 0.0 | 0.56 |
| histogramServer.R | 13 | 13 | 0 | 0.0 | 0.79 |
| histogramOutput.R | 13 | 12 | 0 | 0.0 | 0.88 |
| utils_find_vars.R | 5 | 15 | 0 | 0.0 | 0.80 |
| modsquad-package.R | 2 | 17 | 0 | 0.0 | 0.84 |
| \_disable_autoload.R | 0 | 2 | 0 | 0.0 | 1.00 |

## Untested functions

Any function whose name never appears in a file under `tests/` is listed
below.

- `selectDataVarUI`
- `selectVarInput`
- `datasetInput`
- `histogramServer`
- `DataVarUI`
- `DataVarServer`
- `selectDataVarApp2`
- `histogramOutput`

This list comes from a name match, not line coverage. See
[`vignette("code-health")`](https://mjfrigaard.github.io/modsquad/articles/code-health.md)
for line coverage with `covr`.

## Reproducing the report

To run the report yourself, install `glockr` from GitHub and point it at
the package root:

``` r

# install.packages("pak")
pak::pak("mjfrigaard/glockr")
glockr::glockr_report(".")
```

`glockr` needs `scc` on the `PATH`. If `scc` lives somewhere else, set
`options(glockr.scc_path = "/path/to/scc")`.
