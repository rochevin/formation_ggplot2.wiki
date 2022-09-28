# Data manipulation with `Tidyverse`

## Read/write tibbles: `readr::read_*` / `readr::write_*`

__Read/write tibbles:__ :

* `readr::read_*`:

    * `read_csv`: comma delimited files.
    * `read_csv2`: semi-colon delimited files.
    * `read_tsv`: tab delimited files.
    * `read_delim`: any delimiter.
* `readr::write_*`:

    * `write_csv`: comma delimited files.
    * `write_csv2`: semi-colon delimited files.
    * `write_tsv`: tab delimited files.
    * `write_delim`: any delimiter.

### Example

```r
read_tsv("iris.tsv",
         col_types = cols(
            Sepal.Length = col_double(),Sepal.Width = col_double(),
            Petal.Length = col_double(),Petal.Width = col_double(),
            Species = col_character()
         )
    )
```

```
## # A tibble: 150 x 5
##    Sepal.Length Sepal.Width Petal.Length Petal.Width Species
##           <dbl>       <dbl>        <dbl>       <dbl> <chr>  
##  1          5.1         3.5          1.4         0.2 setosa 
##  2          4.9         3            1.4         0.2 setosa 
##  3          4.7         3.2          1.3         0.2 setosa 
##  4          4.6         3.1          1.5         0.2 setosa 
##  5          5           3.6          1.4         0.2 setosa 
##  6          5.4         3.9          1.7         0.4 setosa 
##  7          4.6         3.4          1.4         0.3 setosa 
##  8          5           3.4          1.5         0.2 setosa 
##  9          4.4         2.9          1.4         0.2 setosa 
## 10          4.9         3.1          1.5         0.1 setosa 
## # … with 140 more rows
```

##Using `tidyr` to reshape data

### Use `tidyr::pivot_longer()` and `tidyr::pivot_wider()` to reorganize the value.

```r
iris.tbl <- iris %>% 
    dplyr::mutate(Individual = 1:dplyr::n())
    tidyr::pivot_longer(-Species:-Individual,names_to = "Type",values_to = "obs")
iris.tbl
```

```
# A tibble: 600 × 4
   Species Individual Type           obs
   <fct>        <int> <chr>        <dbl>
 1 setosa           1 Sepal.Length   5.1
 2 setosa           1 Sepal.Width    3.5
 3 setosa           1 Petal.Length   1.4
 4 setosa           1 Petal.Width    0.2
 5 setosa           2 Sepal.Length   4.9
 6 setosa           2 Sepal.Width    3  
 7 setosa           2 Petal.Length   1.4
 8 setosa           2 Petal.Width    0.2
 9 setosa           3 Sepal.Length   4.7
10 setosa           3 Sepal.Width    3.2
```

```{r eval=F, echo = T}
treatments %>% tibble::rownames_to_column("person") %>%
    tidyr::gather(key="treatment",value = "result",-person)
```

```r
iris.tbl %>% pivot_wider(names_from = Type,values_from = obs)
```


```
# A tibble: 150 × 6
   Species Individual Sepal.Length Sepal.Width Petal.Length Petal.Width
   <fct>        <int>        <dbl>       <dbl>        <dbl>       <dbl>
 1 setosa           1          5.1         3.5          1.4         0.2
 2 setosa           2          4.9         3            1.4         0.2
 3 setosa           3          4.7         3.2          1.3         0.2
 4 setosa           4          4.6         3.1          1.5         0.2
 5 setosa           5          5           3.6          1.4         0.2
 6 setosa           6          5.4         3.9          1.7         0.4
 7 setosa           7          4.6         3.4          1.4         0.3
 8 setosa           8          5           3.4          1.5         0.2
 9 setosa           9          4.4         2.9          1.4         0.2
10 setosa          10          4.9         3.1          1.5         0.1
```
`

### Use `separate` to split one column into multiples columns

```r
iris.tbl <- iris.trbl %>% tidyr::separate(Type,into = c("Part","Metric"),se="\\.")
iris.tbl
```

```
# A tibble: 600 × 5
   Species Individual Part  Metric   obs
   <fct>        <int> <chr> <chr>  <dbl>
 1 setosa           1 Sepal Length   5.1
 2 setosa           1 Sepal Width    3.5
 3 setosa           1 Petal Length   1.4
 4 setosa           1 Petal Width    0.2
 5 setosa           2 Sepal Length   4.9
 6 setosa           2 Sepal Width    3  
 7 setosa           2 Petal Length   1.4
 8 setosa           2 Petal Width    0.2
 9 setosa           3 Sepal Length   4.7
10 setosa           3 Sepal Width    3.2
# … with 590 more rows
```