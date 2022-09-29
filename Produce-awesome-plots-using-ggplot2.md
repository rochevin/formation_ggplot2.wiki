Untitled
================

# Produce awesome plots using `ggplot2`

## Solution for Differential Expression analysis

### Read the data

``` r
dataset <- "DE_result_edgeR_1_0.05_CvsC_OHT_table.tsv"
dataset <- dataset %>% read_tsv()
```

    ## Rows: 12382 Columns: 9
    ## ── Column specification ────────────────────────────────────────────────────────
    ## Delimiter: "\t"
    ## chr (2): rowname, Gene.name
    ## dbl (7): logFC, logCPM, LR, PValue, p.adj, FILTER.FC, FILTER.P
    ## 
    ## ℹ Use `spec()` to retrieve the full column specification for this data.
    ## ℹ Specify the column types or set `show_col_types = FALSE` to quiet this message.

    ## # A tibble: 12,382 × 9
    ##    rowname        logFC logCPM      LR PValue p.adj FILTER.FC FILTER.P Gene.name
    ##    <chr>          <dbl>  <dbl>   <dbl>  <dbl> <dbl>     <dbl>    <dbl> <chr>    
    ##  1 ENSG000000… -0.00411   4.65 0.00101  0.975 1.00          0        0 TSPAN6   
    ##  2 ENSG000000…  0.0447    5.30 0.159    0.690 1.00          0        0 DPM1     
    ##  3 ENSG000000… -0.0252    2.78 0.0215   0.883 1.00          0        0 SCYL3    
    ##  4 ENSG000000… -0.0467    4.78 0.0998   0.752 1.00          0        0 C1orf112 
    ##  5 ENSG000000…  0.351     1.22 1.04     0.308 0.939         0        0 CFH      
    ##  6 ENSG000000… -0.0307    5.56 0.0581   0.810 1.00          0        0 FUCA2    
    ##  7 ENSG000000… -0.0262    5.27 0.0509   0.822 1.00          0        0 GCLC     
    ##  8 ENSG000000…  0.0491    5.67 0.188    0.665 1.00          0        0 NFYA     
    ##  9 ENSG000000… -0.254     2.78 2.23     0.135 0.736         0        0 STPG1    
    ## 10 ENSG000000… -0.178     5.05 1.89     0.169 0.794         0        0 NIPAL3   
    ## # … with 12,372 more rows

-   `rowname`: gene ID (Ensembl).
-   `logFC`: log2 ratio between expression of the treatment and the
    control condition.
-   `logCPM`: average expression for this gene.
-   `p.adj`: is the logFC significant ?
-   `Gene.name`: Name of the gene.

### A first plot

``` r
dataset %>% ggplot(aes(x=logFC,y=-log10(p.adj))) +
  geom_point() +
  coord_cartesian(xlim=c(-2,2)) +
  geom_hline(yintercept = -log10(0.05),linetype="dashed") +
  geom_vline(xintercept = c(-1,1),linetype="dashed")
```

![](Produce-awesome-plots-using-ggplot2_files/figure-gfm/unnamed-chunk-3-1.png)<!-- -->

### Gene classification using the fold change and the p-value

``` r
dataset <- dataset %>% mutate(Type = case_when(
  p.adj< 0.05 & logFC > 1 ~ "Upregulated",
  p.adj< 0.05 & logFC < -1 ~ "Downregulated",
  TRUE ~ "None"
))
dataset %>% count(Type)
```

    ## # A tibble: 3 × 2
    ##   Type              n
    ##   <chr>         <int>
    ## 1 Downregulated    12
    ## 2 None          12314
    ## 3 Upregulated      56

``` r
dataset %>% ggplot(aes(x=logFC,y=-log10(p.adj))) +
  geom_point(aes(col=Type)) +
  coord_cartesian(xlim=c(-2,2)) +
  geom_hline(yintercept = -log10(0.05),linetype="dashed") +
  geom_vline(xintercept = c(-1,1),linetype="dashed")
```

![](Produce-awesome-plots-using-ggplot2_files/figure-gfm/unnamed-chunk-5-1.png)<!-- -->

### Add the number of genes by category to the annotation

``` r
require(glue)
```

    ## Le chargement a nécessité le package : glue

``` r
dataset <- dataset %>% group_by(Type) %>% mutate(number_Type = dplyr::n()) %>% 
  mutate(Type_nb = glue("{Type} ({number_Type})"))
```

### Build specific color by gene annotation

``` r
require(ggtext)
```

    ## Le chargement a nécessité le package : ggtext

``` r
dataset <- dataset %>% mutate(color = case_when(
  Type == "Upregulated" ~ "#c0392b",
  Type == "Downregulated" ~ "#2980b9",
  TRUE ~ "#535c68"
)) %>% 
  mutate(Type_nb = as.factor(glue("<i style='color:{color}'>{Type}</i> ({number_Type})"))) 
```

``` r
p1 <- dataset %>% ggplot(aes(x=logFC,y=-log10(p.adj))) +
  geom_point(aes(col=color)) +
  scale_color_identity(labels=levels(dataset$Type_nb),guide="legend") +
  geom_hline(yintercept = -log10(0.05),linetype="dashed") +
  geom_vline(xintercept = c(-1,1),linetype="dashed") +
  theme(legend.text = element_markdown())
p1
```

![](Produce-awesome-plots-using-ggplot2_files/figure-gfm/unnamed-chunk-8-1.png)<!-- -->

### Label gene top of their respective category (need `ggrepel` package)

Here we need the top 15 of each category

``` r
require(ggrepel)
```

    ## Le chargement a nécessité le package : ggrepel

``` r
dataset_label <- dataset %>% filter(Type != "None") %>% 
  group_by(Type) %>% arrange(desc(abs(logFC))) %>%  slice(1:15)


p2 <- p1 + geom_label_repel(data=dataset_label,aes(label=Gene.name,col=color),fill=NA,box.padding = 1,max.overlaps = Inf,show.legend = F)
```

### We can enhance the plot using a custom theme, and with adding title/subtitle/ect …

``` r
theme_set(theme_classic(base_size=12,base_family = "Open Sans"))
theme_update(legend.text = element_markdown(),
             legend.position ="bottom",
             plot.title.position = "plot",
             plot.caption.position = "plot",
             plot.title = ggtext::element_markdown(),
             plot.subtitle = ggtext::element_markdown(),
             plot.caption = ggtext::element_markdown(),
             legend.title = ggtext::element_markdown(),
             axis.title.x = ggtext::element_markdown(),
             axis.title.y = ggtext::element_markdown()
             )
p2 + labs(
  title = "Differential expression analysis after **DNA double-strand break damage induction**",
  subtitle = 'from RNA-seq data between two conditions : *OHT* (DSB damage induction) and *untreated*.',
  caption = "Data accession **E-MTAB-6318**",
  x = "**Fold-Change** after damage induction <br>(Log2)", 
  y = "**Adjusted P-value** <br>(-log10)",
  color = "Fold-change <br>(categorical)"
)
```

    ## Warning: Removed 1 rows containing missing values (geom_label_repel).

![](Produce-awesome-plots-using-ggplot2_files/figure-gfm/unnamed-chunk-10-1.png)<!-- -->
