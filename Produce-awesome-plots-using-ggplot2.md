# Produce awesome plots using `ggplot2`

## Solution for Differential Expression analysis

### Read the data

```r
dataset <- "DE_result_edgeR_1_0.05_CvsC_OHT_table.tsv"
dataset <- dataset %>% read_tsv()
```

```
# A tibble: 12,382 × 5
   rowname            logFC logCPM p.adj Gene.name
   <chr>              <dbl>  <dbl> <dbl> <chr>    
 1 ENSG00000000003 -0.00411   4.65 1.00  TSPAN6   
 2 ENSG00000000419  0.0447    5.30 1.00  DPM1     
 3 ENSG00000000457 -0.0252    2.78 1.00  SCYL3    
 4 ENSG00000000460 -0.0467    4.78 1.00  C1orf112 
 5 ENSG00000000971  0.351     1.22 0.939 CFH      
 6 ENSG00000001036 -0.0307    5.56 1.00  FUCA2    
 7 ENSG00000001084 -0.0262    5.27 1.00  GCLC     
 8 ENSG00000001167  0.0491    5.67 1.00  NFYA     
 9 ENSG00000001460 -0.254     2.78 0.736 STPG1    
10 ENSG00000001461 -0.178     5.05 0.794 NIPAL3   
# … with 12,372 more rows
```

* `rowname`: gene ID (Ensembl).
* `logFC`: log2 ratio between expression of the treatment and the control condition.
* `logCPM`: average expression for this gene.
* `p.adj`: is the logFC significant ? 
* `Gene.name`: Name of the gene. 

### A first plot

```r
dataset %>% ggplot(aes(x=logFC,y=-log10(p.adj))) +
  geom_point() +
  coord_cartesian(xlim=c(-2,2)) +
  geom_hline(yintercept = -log10(0.05),linetype="dashed") +
  geom_vline(xintercept = c(-1,1),linetype="dashed")
```

### Gene classification using the fold change and the p-value

```r
dataset <- dataset %>% mutate(Type = case_when(
  p.adj< 0.05 & logFC > 1 ~ "Upregulated",
  p.adj< 0.05 & logFC < -1 ~ "Downregulated",
  TRUE ~ "None"
))
dataset %>% count(Type)
```

```r
dataset %>% ggplot(aes(x=logFC,y=-log10(p.adj))) +
  geom_point(aes(col=Type)) +
  coord_cartesian(xlim=c(-2,2)) +
  geom_hline(yintercept = -log10(0.05),linetype="dashed") +
  geom_vline(xintercept = c(-1,1),linetype="dashed")
```

### Add the number of genes by category to the annotation

```r
require(glue)

dataset <- dataset %>% group_by(Type) %>% mutate(number_Type = dplyr::n()) %>% 
  mutate(Type_nb = glue("{Type} ({number_Type})"))
```

### Build specific color by gene annotation

```r
require(ggtext)


dataset <- dataset %>% mutate(color = case_when(
  Type == "Upregulated" ~ "#c0392b",
  Type == "Downregulated" ~ "#2980b9",
  TRUE ~ "#535c68"
)) %>% 
  mutate(Type_nb = as.factor(glue("<i style='color:{color}'>{Type}</i> ({number_Type})"))) 
```

```r
p1 <- dataset %>% ggplot(aes(x=logFC,y=-log10(p.adj))) +
  geom_point(aes(col=color)) +
  scale_color_identity(labels=levels(dataset$Type_nb),guide="legend") +
  geom_hline(yintercept = -log10(0.05),linetype="dashed") +
  geom_vline(xintercept = c(-1,1),linetype="dashed") +
  theme(legend.text = element_markdown())
p1
```

### Label gene top of their respective category (need `ggrepel` package)

Here we need the top 15 of each category

```r
require(ggrepel)

dataset_label <- dataset %>% filter(Type != "None") %>% 
  group_by(Type) %>% arrange(desc(abs(logFC))) %>%  slice(1:15)


p2 <- p1 + geom_label_repel(data=dataset_label,aes(label=Gene.name,col=color),fill=NA,box.padding = 1,max.overlaps = Inf,show.legend = F)
```

### We can enhance the plot using a custom theme, and with adding title/subtitle/ect ...

```r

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