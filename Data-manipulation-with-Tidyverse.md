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

```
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

Use `tidyr::pivot_longer()` and `tidyr::pivot_wider()` to reorganize the value.

```r
treatment.3 <- treatments %>% tibble::rownames_to_column("person") %>%
    tidyr::gather(key="treatment",value = "result",-person)
```

```{r eval=F, echo = T}
treatments %>% tibble::rownames_to_column("person") %>%
    tidyr::gather(key="treatment",value = "result",-person)
```

```{r}
treatment.3
```

```{r echo=TRUE, message=FALSE, warning=FALSE}
treatment.3 %>% spread(key = "treatment",value = "result")
```

##Using `tidyr` to reshape data

```{r echo=TRUE, message=FALSE, warning=FALSE}
treatment.3 %>% separate(person,into = c("First Name","Last Name"),sep=" ")
```

