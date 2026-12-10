# Code health

## Tests

The tests are in three layers:

- Unit tests (`testthat`): the
  [`find_vars()`](https://mjfrigaard.github.io/modsquad/reference/find_vars.md)
  helper, run directly with no mocks
- Module tests
  ([`shiny::testServer()`](https://rdrr.io/pkg/shiny/man/testServer.html)):
  the module servers
  ([`datasetServer()`](https://mjfrigaard.github.io/modsquad/reference/datasetServer.md),
  [`selectVarServer()`](https://mjfrigaard.github.io/modsquad/reference/selectVarServer.md),
  and
  [`selectDataVarServer()`](https://mjfrigaard.github.io/modsquad/reference/selectDataVarServer.md))
  and the demo app functions, which set inputs and check the returned
  reactive values
- App tests (`shinytest2`): system tests on the demo apps in `inst/dev`
  (`datasetApp`, `selectVarApp`, `histogramApp`, and `gghistApp`) in a
  headless browser, which check the inputs, the exported reactive
  values, the logged input changes, and the `gghistApp` plot snapshot

The `shinytest2` tests need a Chromium-based browser. If `chromote`
cannot find one, point it at the browser with `CHROMOTE_CHROME` (for
example, `/usr/bin/brave-browser`). The app tests pass the demo app
folders from the installed package
(`system.file("dev", ..., package = "modsquad")`) to
`shinytest2::AppDriver$new()`, so they run against the installed package
during `R CMD check` and `covr`. `AppDriver` skips them on CRAN; set
`NOT_CRAN` before measuring coverage so `covr` counts the app code they
reach:

``` r

Sys.setenv(NOT_CRAN = "true")
```

Run the tests, then measure line coverage with `covr`:

``` r

testthat::test_local("..", reporter = "summary", stop_on_failure = FALSE)
#> datasetApp: 
#>  output$data:
#>  <table  class = 'table shiny-table table- spacing-s' style = 'width:auto;'>
#> <thead> <tr> <th style='text-align: right;'> weight </th> <th style='text-align: left;'> feed </th>  </tr> </thead> <tbody>
#>   <tr> <td align="right"> 179.00 </td> <td> horsebean </td> </tr>
#>   <tr> <td align="right"> 160.00 </td> <td> horsebean </td> </tr>
#>   <tr> <td align="right"> 136.00 </td> <td> horsebean </td> </tr>
#>   <tr> <td align="right"> 227.00 </td> <td> horsebean </td> </tr>
#>   <tr> <td align="right"> 217.00 </td> <td> horsebean </td> </tr>
#>   <tr> <td align="right"> 168.00 </td> <td> horsebean </td> </tr>
#>    </tbody> </table> 
#> .
#>     datasetApp: input$`dataset-dataset` 
#> .
#>     datasetApp: is.data.frame(data()) 
#> .
#>     datasetApp: names(data()) 
#> .
#>     datasetApp: class(output$data) 
#> 
#> datasetServer: .
#>     datasetServer: dataset$input is NULL 
#> .
#>     datasetServer: dataset$input 
#> .
#>     datasetServer: class(session$returned()) 
#> .
#>     datasetServer: is.matrix(session$returned()) 
#> .
#>     datasetServer: typeof(session$returned()) 
#> 
#> find_vars: .
#>     find_vars: is.double() 
#> .
#>     find_vars: is.character() 
#> .
#>     find_vars: error: data 
#> .
#>     find_vars: error: filter 
#> 
#> selectDataVarApp: 
#>  output$out:
#>  <table  class = 'table shiny-table table- spacing-s' style = 'width:auto;'>
#> <thead> <tr> <th style='text-align: right;'> Ozone </th>  </tr> </thead> <tbody>
#>   <tr> <td align="right">  41 </td> </tr>
#>   <tr> <td align="right">  36 </td> </tr>
#>   <tr> <td align="right">  12 </td> </tr>
#>   <tr> <td align="right">  18 </td> </tr>
#>   <tr> <td align="right" class='NA'> NA </td> </tr>
#>   <tr> <td align="right">  28 </td> </tr>
#>    </tbody> </table> 
#> .
#>     selectDataVarApp: input$`var-var-var` 
#> .
#>     selectDataVarApp: input$`var-data-dataset` 
#> .
#>     selectDataVarApp: is.reactive(var) 
#>   Ozone
#> 1    41
#> 2    36
#> 3    12
#> 4    18
#> 5    NA
#> 6    28
#> 
#> selectDataVarServer: .
#>     selectDataVarServer: is.reactive(data) 
#> .
#>     selectDataVarServer: is.reactive(var) 
#> 
#> selectVarApp: 
#>  output$out:
#>  <table  class = 'table shiny-table table- spacing-s' style = 'width:auto;'>
#> <thead> <tr> <th style='text-align: right;'> Ozone </th>  </tr> </thead> <tbody>
#>   <tr> <td align="right">  41 </td> </tr>
#>   <tr> <td align="right">  36 </td> </tr>
#>   <tr> <td align="right">  12 </td> </tr>
#>   <tr> <td align="right">  18 </td> </tr>
#>   <tr> <td align="right" class='NA'> NA </td> </tr>
#>   <tr> <td align="right">  28 </td> </tr>
#>    </tbody> </table> 
#> .
#>     selectVarApp: is.reactive(var) 
#> .
#>     selectVarApp: input$`var-var` 
#> .
#>     selectVarApp: is.reactive(data) 
#> .
#>     selectVarApp: is.data.frame(data()) 
#> .
#>     selectVarApp: data()[[input$`var-var`]] 
#> 
#> selectVarServer: .
#>     selectVarServer: is.reactive(data()) 
#> .
#>     selectVarServer: find_vars() 
#> .
#>     selectVarServer: input$var 
#> .
#>     selectVarServer: session$returned() 
#> 
#> shinytest2-datasetApp: .
#> shinytest2-gghistApp: S
#> shinytest2-histogramApp: .....
#> shinytest2-selectVarApp: ..
#> shinytest2: 1W
#> 
#> ══ Skipped ═════════════════════════════════════════════════════════════════════
#> 1. {shinytest2}: gghistApp ('test-shinytest2-gghistApp.R:12:3') - Reason: On CI
#> 
#> ══ Warnings ════════════════════════════════════════════════════════════════════
#> 1. {shinytest2} recording: histogramApp ('test-shinytest2.R:14:3') - Diff in snapshot file `shinytest2histogramApp-001.json`
#> < before                                                             
#> > after                                                              
#> @@ 7,6 / 7,6 @@                                                      
#>     "output": {                                                      
#>       "hist-hist": {                                                 
#> <       "src": "[image data hash: deceeaa2fec27969326b57c10ac753a2]",
#> >       "src": "[image data hash: 2ba39c7b303bceb716ae2699bc8491e6]",
#> <       "width": 682.6640625,                                        
#> >       "width": 682.65625,                                          
#>         "height": 400,                                               
#>         "alt": "Plot object",                                        
#> @@ 21,8 / 21,8 @@                                                    
#>               },                                                     
#>               "range": {                                             
#> <               "left": 157.4778461538461,                           
#> >               "left": 78.79574780058647,                           
#> <               "right": 1284.668740384615,                          
#> >               "right": 642.2974523460412,                          
#> <               "bottom": 603.1600000000001,                         
#> >               "bottom": 301.08,                                    
#> <               "top": 156.44                                        
#> >               "top": 77.71999999999998                             
#>               },                                                     
#>               "log": {                                               
#> @@ 36,6 / 36,6 @@                                                    
#>           ],                                                         
#>           "dims": {                                                  
#> <           "width": 1365.328125,                                    
#> >           "width": 682.65625,                                      
#> <           "height": 800                                            
#> >           "height": 400                                            
#>           }                                                          
#>         }                                                            
#> 
#> ══ Failed ══════════════════════════════════════════════════════════════════════
#> ── 1. Failure ('test-shinytest2.R:14:3'): {shinytest2} recording: histogramApp ─
#> Snapshot of `file` has changed.
#> Differences:
#> old[6:13] vs new[6:13]
#>     },
#>     "output": {
#>       "hist-hist": {
#> -       "src": "[image data hash: deceeaa2fec27969326b57c10ac753a2]",
#> +       "src": "[image data hash: 2ba39c7b303bceb716ae2699bc8491e6]",
#> -       "width": 682.6640625,
#> +       "width": 682.65625,
#>         "height": 400,
#>         "alt": "Plot object",
#>         "coordmap": {
#> old[20:29] vs new[20:29]
#>                 "top": 6.24
#>               },
#>               "range": {
#> -               "left": 157.4778461538461,
#> +               "left": 78.79574780058647,
#> -               "right": 1284.668740384615,
#> +               "right": 642.2974523460412,
#> -               "bottom": 603.1600000000001,
#> +               "bottom": 301.08,
#> -               "top": 156.44
#> +               "top": 77.71999999999998
#>               },
#>               "log": {
#>                 "x": null,
#>      old                             | new                               
#> [35]           }                     |           }                   [35]
#> [36]         ],                      |         ],                    [36]
#> [37]         "dims": {               |         "dims": {             [37]
#> [38]           "width": 1365.328125, -           "width": 682.65625, [38]
#> [39]           "height": 800         -           "height": 400       [39]
#> [40]         }                       |         }                     [40]
#> [41]       }                         |       }                       [41]
#> [42]     },                          |     },                        [42]
#> * Run `testthat::snapshot_accept("shinytest2/", "/home/runner/work/modsquad/modsquad/tests/testthat")` to accept the change.
#> * Run `testthat::snapshot_review("shinytest2/", "/home/runner/work/modsquad/modsquad/tests/testthat")` to review the change.
#> Backtrace:
#>     ▆
#>  1. └─app$expect_values() at test-shinytest2.R:14:3
#>  2.   └─shinytest2:::app_expect_values(...)
#>  3.     └─shinytest2:::app__expect_snapshot_file(...)
#>  4.       ├─base::withCallingHandlers(...)
#>  5.       └─testthat::expect_snapshot_file(...)
#> 
#> ══ DONE ════════════════════════════════════════════════════════════════════════
```

``` r

cov <- covr::package_coverage("..")
cov
#> modsquad Coverage: 61.19%
#> R/histogramApp.R: 0.00%
#> R/histogramOutput.R: 0.00%
#> R/histogramServer.R: 0.00%
#> R/utils.R: 50.00%
#> R/selectDataVarApp.R: 54.84%
#> R/selectVar.R: 94.44%
#> R/dataset.R: 100.00%
#> R/datasetApp.R: 100.00%
#> R/selectDataVar.R: 100.00%
#> R/selectVarApp.R: 100.00%
#> R/utils_find_vars.R: 100.00%
```

``` r

covr::zero_coverage(cov)
#>                 filename         functions line value
#> 24      R/histogramApp.R      histogramApp   19     0
#> 25      R/histogramApp.R      histogramApp   20     0
#> 26      R/histogramApp.R      histogramApp   21     0
#> 27      R/histogramApp.R      histogramApp   22     0
#> 28      R/histogramApp.R      histogramApp   23     0
#> 29      R/histogramApp.R      histogramApp   25     0
#> 30      R/histogramApp.R      histogramApp   26     0
#> 31      R/histogramApp.R      histogramApp   27     0
#> 32      R/histogramApp.R      histogramApp   32     0
#> 33      R/histogramApp.R      histogramApp   33     0
#> 34      R/histogramApp.R      histogramApp   34     0
#> 35      R/histogramApp.R      histogramApp   35     0
#> 36      R/histogramApp.R      histogramApp   37     0
#> 37      R/histogramApp.R      histogramApp   38     0
#> 38      R/histogramApp.R      histogramApp   39     0
#> 39      R/histogramApp.R      histogramApp   40     0
#> 40      R/histogramApp.R      histogramApp   44     0
#> 41   R/histogramOutput.R   histogramOutput   14     0
#> 42   R/histogramOutput.R   histogramOutput   15     0
#> 43   R/histogramOutput.R   histogramOutput   16     0
#> 44   R/histogramOutput.R   histogramOutput   17     0
#> 45   R/histogramOutput.R   histogramOutput   18     0
#> 46   R/histogramOutput.R   histogramOutput   19     0
#> 47   R/histogramOutput.R   histogramOutput   20     0
#> 48   R/histogramOutput.R   histogramOutput   22     0
#> 49   R/histogramOutput.R   histogramOutput   23     0
#> 50   R/histogramServer.R   histogramServer   15     0
#> 51   R/histogramServer.R   histogramServer   16     0
#> 52   R/histogramServer.R   histogramServer   18     0
#> 53   R/histogramServer.R   histogramServer   20     0
#> 54   R/histogramServer.R   histogramServer   21     0
#> 55   R/histogramServer.R   histogramServer   22     0
#> 56   R/histogramServer.R   histogramServer   23     0
#> 57   R/histogramServer.R   histogramServer   24     0
#> 58   R/histogramServer.R   histogramServer   25     0
#> 59   R/histogramServer.R   histogramServer   26     0
#> 67  R/selectDataVarApp.R         DataVarUI   11     0
#> 68  R/selectDataVarApp.R         DataVarUI   12     0
#> 69  R/selectDataVarApp.R         DataVarUI   13     0
#> 70  R/selectDataVarApp.R         DataVarUI   14     0
#> 71  R/selectDataVarApp.R         DataVarUI   15     0
#> 72  R/selectDataVarApp.R         DataVarUI   16     0
#> 73  R/selectDataVarApp.R         DataVarUI   17     0
#> 74  R/selectDataVarApp.R     DataVarServer   38     0
#> 75  R/selectDataVarApp.R     DataVarServer   40     0
#> 76  R/selectDataVarApp.R     DataVarServer   42     0
#> 77  R/selectDataVarApp.R     DataVarServer   43     0
#> 78  R/selectDataVarApp.R     DataVarServer   44     0
#> 79  R/selectDataVarApp.R     DataVarServer   45     0
#> 80  R/selectDataVarApp.R selectDataVarApp2   59     0
#> 114        R/selectVar.R   selectVarServer   66     0
#> 133            R/utils.R             %nin%   11     0
```

Write the coverage as a markdown table:

``` r

cat(covr::coverage_to_markdown(cov), sep = "\n")
```

| File                 | Coverage |
|:---------------------|---------:|
| Total                |   61.19% |
| R/dataset.R          |  100.00% |
| R/datasetApp.R       |  100.00% |
| R/histogramApp.R     |    0.00% |
| R/histogramOutput.R  |    0.00% |
| R/histogramServer.R  |    0.00% |
| R/selectDataVar.R    |  100.00% |
| R/selectDataVarApp.R |   54.84% |
| R/selectVar.R        |   94.44% |
| R/selectVarApp.R     |  100.00% |
| R/utils_find_vars.R  |  100.00% |
| R/utils.R            |   50.00% |

Add branch coverage to see which branches of each `if` and
[`switch()`](https://rdrr.io/r/base/switch.html) the tests take:

``` r

options(covr.branch_coverage = TRUE)
cov <- covr::package_coverage("..")
```

``` r

knitr::kable(covr::tally_coverage(cov, by = "branch"), row.names = FALSE)
```

| filename      | functions       | line | column | branch | label | value |
|:--------------|:----------------|-----:|-------:|-------:|:------|------:|
| R/dataset.R   | datasetInput    |   16 |      3 |      1 | TRUE  |     2 |
| R/dataset.R   | datasetInput    |   16 |      3 |      2 | FALSE |     1 |
| R/selectVar.R | selectVarServer |   63 |      9 |      1 | TRUE  |     3 |
| R/selectVar.R | selectVarServer |   63 |      9 |      2 | FALSE |     0 |

[`vignette("code-complexity")`](https://mjfrigaard.github.io/modsquad/articles/code-complexity.md)
covers the size and complexity of the code.
