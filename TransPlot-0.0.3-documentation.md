# introduction

> here I introduced **bedVis** and **trackVis** functions to visualize **peak files** and **bigwig files** which work better with **trancriptVis**. You can use these functions to make a complex track plot with more ajustable parameters to control you graph produced.

**Note:**

all the test files can be downloaded from:

> **_https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE211475_**

## installation

```R
# install.packages("devtools")
devtools::install_github("junjunlab/transPlotR")
```

# bedVis

> **bedVis** function can be used to visualize peaks data **(bed format)**.

## examples

bed files:

```R
file <- list.files(pattern = '.bed')
file
# [1] "H524-NeuroD1_peaks.bed"  "H524-Promoter_peaks.bed" "H82-NeuroD1_peaks.bed"
# [4] "H82-Promoter_peaks.bed"
```

choose the **region** and **chromesome** to be plotted:

```R
# plot
bedVis(bdFile = file,
       chr = "chr19",
       region.min = 39875973,
       region.max = 39919857)
```

![](https://files.mdnice.com/user/15573/d0cc6d00-0d1a-4065-b60e-dd23bedf1f5a.png)

collapse the tracks:

```R
# collapse tracks
bedVis(bdFile = file,
       chr = "chr19",
       region.min = 39875973,
       region.max = 39919857,
       collapse = TRUE)
```

![](https://files.mdnice.com/user/15573/86498605-d660-4ac8-be6b-1815fd93a2f0.png)

change color:

```R
# change colors
bedVis(bdFile = file,
       chr = "chr19",
       region.min = 39875973,
       region.max = 39919857,
       fill = ggsci::pal_d3()(4))
```

![](https://files.mdnice.com/user/15573/4357a830-ae65-4cb4-920b-13ece86a48ab.png)

remove legend:

```R
# change to grey50 and turn off legend
bedVis(bdFile = file,
       chr = "chr19",
       region.min = 39875973,
       region.max = 39919857,
       fill = rep('grey50',4),
       show.legend = FALSE)
```

![](https://files.mdnice.com/user/15573/a061e427-6b57-40e7-a2a8-48c87342493e.png)

add **peak name**:

```R
# add label
bd <-
bedVis(bdFile = file,
       chr = "chr19",
       region.min = 39875973,
       region.max = 39919857,
       add.label = TRUE,label.column = 'name')
bd
```

![](https://files.mdnice.com/user/15573/08e9b6ef-2484-4997-806c-62f121230b82.png)

## cases

you can combine with **trancriptVis** function:

```R
# combine
gtf <- import('hg19.ncbiRefSeq.gtf',format = "gtf") %>%
  data.frame()

p <-
  trancriptVis(gtfFile = gtf,
               Chr = "chr19",
               posStart = 39875973,
               posEnd = 39919857,
               textLabel = "gene_name")

# combine
p %>% insert_bottom(bd)
```

![](https://files.mdnice.com/user/15573/296bee78-512b-4dfd-941f-baf9daf17430.png)

here we can show the results in **IGV**:

![](https://files.mdnice.com/user/15573/b35617e8-b352-4b63-a749-4a3b9a4a5fde.png)

# loadBigWig

> **loadBigWig** function will load bigwig files and transform them into **data.frame** format.

## examples

```R
# test
file <- list.files(pattern = '.bw')
# [1] "H524-Input.bw"    "H524-NeuroD1.bw"  "H524-Promoter.bw" "H82-Input.bw"     "H82-NeuroD1.bw"
# [6] "H82-Promoter.bw"

# read file
mybw <- loadBigWig(file)

# check
head(mybw,3)
#   seqnames start   end width strand score   fileName
# 1    chr19 74845 74945   101      *     1 H524-Input
# 2    chr19 75000 75100   101      *     1 H524-Input
# 3    chr19 80776 80876   101      *     1 H524-Input
```

# trackVis

> **trackVis** function can be used to visualize bigwig files in an elegant way. The **trackVis** will **extend 3000bps upstream and downstream** by defalut. You can set the **extend.up/extend.dn** to ajust a suitable value.

## examples

plot a region:

```R
# load data
load('bWData.Rda')
mybw <- bWData

# plot with specific region
trackVis(bWData = mybw,
         chr = "chr19",
         region.min = 36226490,
         region.max = 36269673)
```

![](https://files.mdnice.com/user/15573/fb26469b-12dd-4293-9397-68307df1bb83.png)

plot a specific gene:

```R
# load gtf
gtf <- import('hg19.ncbiRefSeq.gtf',format = "gtf") %>%
  data.frame()

# plot with specific gene
trackVis(bWData = mybw,
         gtf.file = gtf,
         gene.name = "RAD23A")
```

![](https://files.mdnice.com/user/15573/ff4d874c-be41-4239-9d2b-d112a51458ae.png)

here we show the same results in **IGV**:

![](https://files.mdnice.com/user/15573/78d8c567-31db-4acb-8b4a-d7640c186611.png)

show the color legend:

```R
# show legend
trackVis(bWData = mybw,
         chr = "chr19",
         region.min = 36226490,
         region.max = 36269673,
         show.legend = TRUE)
```

![](https://files.mdnice.com/user/15573/66040b48-de43-4cdc-ba67-53f602e94f3d.png)

remove Y axis information:

```R
# remove axis info
trackVis(bWData = mybw,
         gtf.file = gtf,
         gene.name = "RAD23A",
         xAxis.info = FALSE,
         yAxis.info = FALSE)
```

![](https://files.mdnice.com/user/15573/10f8f2d3-2924-4483-b88a-d68449365797.png)

change a theme:

```R
# change theme
trackVis(bWData = mybw,
         gtf.file = gtf,
         gene.name = "RAD23A",
         yAxis.info = FALSE,
         theme = "bw")
```

![](https://files.mdnice.com/user/15573/3c0b5704-5c24-448e-8e5d-698a987d1606.png)

change **scales** and **layout**:

```R
# free scales and draw two columns
trackVis(bWData = mybw,
         chr = "chr19",
         region.min = 36226490,
         region.max = 36269673,
         scales = "free",
         ncol = 2,
         label.angle = 90)
```

![](https://files.mdnice.com/user/15573/2ee7b8ce-773c-4f0d-b147-fa12e6841b06.png)

change **track colors**:

```R
# change color
c1 <- trackVis(bWData = mybw,
               gtf.file = gtf,
               gene.name = "RAD23A",
               color = ggsci::pal_npg()(6))

c2 <- trackVis(bWData = mybw,
               gtf.file = gtf,
               gene.name = "RAD23A",
               color = rep('grey20',6))

c3 <- trackVis(bWData = mybw,
               gtf.file = gtf,
               gene.name = "RAD23A",
               color = jjAnno::useMyCol(platte = "stallion",n = 6))

# combine
cowplot::plot_grid(plotlist = list(c1,c2,c3),
                   align = 'hv',ncol = 3)
```

![](https://files.mdnice.com/user/15573/8e3af169-4e91-4714-8ec5-247b20e8ba87.png)

## highlight regions

> sometimes we want to highlight some regions like **peak site** or **modification site** et. **trackVis** can also achive this. You just need to supply a **list object** include `start` and `end` coordinates.

mark **three regions**:

```R
# mark some regions
trackVis(bWData = mybw,
         chr = "chr19",
         region.min = 36226490,
         region.max = 36269673,
         mark.region = list(c(36230500,36235000,36247500,36265000),
                            c(36232800,36241000,36250000,36267000)))
```

![](https://files.mdnice.com/user/15573/267797b3-e72a-41dc-83af-593b1cf6ea00.png)

ajust the color **alpha**:

```R
# change alpha
trackVis(bWData = mybw,
         chr = "chr19",
         region.min = 36226490,
         region.max = 36269673,
         mark.region = list(c(36230500,36235000,36247500,36265000),
                            c(36232800,36241000,36250000,36267000)),
         mark.alpha = 0.2)
```

![](https://files.mdnice.com/user/15573/4c8874dc-181e-49e8-bd3f-434db2b8eb6e.png)

**changing the marked regions color** also is acceptable:

```R
# change color
trackVis(bWData = mybw,
         chr = "chr19",
         region.min = 36226490,
         region.max = 36269673,
         mark.region = list(c(36230500,36235000,36247500,36265000),
                            c(36232800,36241000,36250000,36267000)),
         mark.alpha = 0.2,
         mark.col = ggsci::pal_aaas()(4))
```

![](https://files.mdnice.com/user/15573/eb54b719-4194-47c7-b68c-bd4014a9cb40.png)

change a theme:

```R
# change theme
trackVis(bWData = mybw,
         chr = "chr19",
         region.min = 36226490,
         region.max = 36269673,
         mark.region = list(c(36230500,36235000,36247500,36265000),
                            c(36232800,36241000,36250000,36267000)),
         mark.alpha = 0.2,
         theme = "bw",yAxis.info = FALSE)
```

![](https://files.mdnice.com/user/15573/78177869-2842-4b50-a6a1-84a6eea016c9.png)

giving a gene name to plot with marked regions:

```R
# define gene name with mark region
trackVis(bWData = mybw,
         gtf.file = gtf,
         gene.name = "RAD23A",
         mark.region = list(c(13056500,13064000),
                            c(13058400,13065000)),
         mark.alpha = 0.2,
         label.face = 'plain')
```

![](https://files.mdnice.com/user/15573/97db08a7-6e04-4cfc-863d-d1462c6d445f.png)

## new style y axis

> here I provide **a new style Y axis** which often ocurrs in papers, you can try this style.

add a new style Y axis:

```R
# add new y range
trackVis(bWData = mybw,
         chr = "chr19",
         region.min = 36226490,
         region.max = 36269673,
         mark.region = list(c(36230500,36235000,36247500,36265000),
                            c(36232800,36241000,36250000,36267000)),
         mark.alpha = 0.2,
         theme = "bw",yAxis.info = FALSE,
         new.yaxis = TRUE)
```

![](https://files.mdnice.com/user/15573/26e2203b-853b-4aa0-abe4-751266740958.png)

you can ajust the **pos.ration** arg to palace the label:

```R
# ajust position
trackVis(bWData = mybw,
         chr = "chr19",
         region.min = 36226490,
         region.max = 36269673,
         mark.region = list(c(36230500,36235000,36247500,36265000),
                            c(36232800,36241000,36250000,36267000)),
         mark.alpha = 0.2,
         theme = "bw",yAxis.info = FALSE,
         new.yaxis = TRUE,
         pos.ratio = c(0.95,0.8))
```

![](https://files.mdnice.com/user/15573/506e1af2-525d-4e6e-8d53-cf0c058e2022.png)

## order

> you can also change the plot orders through **sample.order** arg.

change the orders:

```R
# ajust order
order <- c("H524-Input","H82-Input","H524-NeuroD1","H524-Promoter","H82-NeuroD1","H82-Promoter")

trackVis(bWData = mybw,
         gtf.file = gtf,
         gene.name = "RAD23A",
         mark.region = list(c(13056500,13064000),
                            c(13058400,13065000)),
         mark.alpha = 0.2,
         label.face = 'plain',
         sample.order = order)
```

![](https://files.mdnice.com/user/15573/42afe887-9b6d-4b1d-b3a5-0ac96b553f69.png)

## cases

let's see some cases working with other functions.

```R
ptrack <- trackVis(bWData = mybw,
                   chr = "chr19",
                   region.min = 36226490,
                   region.max = 36269673)

trans <-
trancriptVis(gtfFile = gtf,
             Chr = "chr19",
             posStart = 36226490 - 3000,
             posEnd = 36269673 + 3000,
             addNormalArrow = FALSE,
             newStyleArrow = T,
             absSpecArrowLen = T,
             speArrowRelLen = 0.2,
             textLabel = "gene_name",
             textLabelSize = 3,
             relTextDist = 0.5,
             exonWidth = 0.9)

# combine
ptrack %>% insert_bottom(trans,height = 0.75)
```

![](https://files.mdnice.com/user/15573/ca4dc33b-85ab-45e0-86e4-640b14987038.png)

**IGV**:

![](https://files.mdnice.com/user/15573/47e23287-c8e6-4667-9da5-0a62b049815f.png)

collapse the gene structures:

```R
trans <-
trancriptVis(gtfFile = gtf,
             Chr = "chr19",
             posStart = 36226490 - 3000,
             posEnd = 36269673 + 3000,
             absSpecArrowLen = T,
             speArrowRelLen = 0.2,
             textLabel = "gene_name",
             textLabelSize = 4,
             relTextDist = 0.2,
             exonWidth = 0.5,
             collapse = T)

# combine
ptrack %>% insert_bottom(trans,height = 0.1)
```

![](https://files.mdnice.com/user/15573/7c90cbd4-c033-4ee8-af53-ccb224147c9c.png)

supply with gene name:

```R
RAD23A <-
  trackVis(bWData = mybw,
           gtf.file = gtf,
           gene.name = "RAD23A",
           extend.up = 500,
           extend.dn = 1000,
           xAxis.info = F)

p <-
  trancriptVis(gtfFile = gtf,
               gene = "RAD23A",
               relTextDist = -0.5,
               exonWidth = 0.5,
               exonColorBy = 'transcript_id',
               textLabelSize = 4,
               addNormalArrow = FALSE,
               newStyleArrow = TRUE) +
  xlab('')

# combine
RAD23A %>% insert_bottom(p,height = 0.3)
```

![](https://files.mdnice.com/user/15573/ac9663da-04d5-4b77-8ac4-a1c6c266b918.png)

**IGV** shows:

![](https://files.mdnice.com/user/15573/4f51cf43-4e8c-4e34-8550-ee0224c10be2.png)

change transcript colors:

```R
# change transcript color
p <-
  trancriptVis(gtfFile = gtf,
               gene = "RAD23A",
               relTextDist = -0.5,
               exonWidth = 0.5,
               exonFill = 'black',
               arrowCol = 'black',
               textLabelSize = 3,
               addNormalArrow = FALSE,
               newStyleArrow = TRUE,
               xAxis.info = FALSE,
               textLabel = 'gene_name') +
  xlab('')

# combine
RAD23A %>% insert_bottom(p,height = 0.3)
```

![](https://files.mdnice.com/user/15573/919d51d0-d4de-4511-919b-1a284abecc5d.png)

let's **combine track, gene and peak**:

```R
# track + gene + peak
RAD23A <-
  trackVis(bWData = mybw,
           gtf.file = gtf,
           gene.name = "RAD23A",
           extend.up = 500,
           extend.dn = 1000,
           xAxis.info = F,
           theme = "bw",
           yAxis.info = F,new.yaxis = T,
           pos.ratio = c(0.06,0.8),
           color = jjAnno::useMyCol(platte = "stallion",n = 6))

# peak
bd <- bedVis(bdFile = file,
             chr = "chr19",
             track.width = 0.3,
             show.legend = T)

# combine
RAD23A %>% insert_bottom(p,height = 0.3) %>%
  insert_bottom(bd,height = 0.15)
```

![](https://files.mdnice.com/user/15573/c95ba29e-8837-4a33-950c-a4dc76ccdc8d.png)

# linkVis

> **linkVis** can be used to visualize **chromtin accessbility** , **peak correlation** or **modification site relation** on the chromosome coordinate.

## test data

```R
# load data
link <- read.table('link-data.txt',header = T)

# check
head(link,3)
#    chr  start    end   grou      val
# 1 chr1 714173 714486 group1  5.38023
# 2 chr1 714173 968410 group1 10.56281
# 3 chr1 714173 995186 group1  4.04307
```

## examples

default plot:

```R
# no facet
linkVis(linkData = link,
        start = "start",
        end = "end",
        link.aescolor = "black",
        facet = FALSE)
```

![](https://files.mdnice.com/user/15573/24fc0ca9-d244-4c99-9642-295d7eee5247.png)

ajust the **curvature**:

```R
# change curvature
linkVis(linkData = link,
        start = "start",
        end = "end",
        link.aescolor = "black",
        facet = FALSE,
        curvature = 0.2)
```

![](https://files.mdnice.com/user/15573/c653d132-d60f-4be3-b4ae-d8900b2a75a1.png)

mapping color:

```R
# mapping color
linkVis(linkData = link,
        start = "start",
        end = "end",
        link.aescolor = "grou",
        facet = FALSE)
```

![](https://files.mdnice.com/user/15573/ac8d970a-e950-4918-b788-3cdb8e61f6ee.png)

you can also change the color what you like:

```R
# change color
linkVis(linkData = link,
        start = "start",
        end = "end",
        link.aescolor = "grou",
        facet = FALSE,
        link.color = c('orange','green'))
```

![](https://files.mdnice.com/user/15573/94070920-8f4b-4be6-87f3-039171f0024c.png)

mapping with continues values:

```R
# mapping continues value
linkVis(linkData = link,
        start = "start",
        end = "end",
        link.aescolor = "val",
        facet = FALSE)
```

![](https://files.mdnice.com/user/15573/cc736127-e4f7-45ca-a85e-115c62d7907b.png)

change color:

```R
# change color
linkVis(linkData = link,
        start = "start",
        end = "end",
        link.aescolor = "val",
        facet = FALSE,
        link.color = c('grey80','red'))
```

![](https://files.mdnice.com/user/15573/a46266c1-41db-4811-9d6f-a7e3ae6dd8ed.png)

remove X axis information:

```R
# remove x Axis info
linkVis(linkData = link,
        start = "start",
        end = "end",
        link.aescolor = "val",
        facet = FALSE,
        link.color = c('grey80','red'),
        xAixs.info = FALSE)
```

![](https://files.mdnice.com/user/15573/2d7d1ddd-0c6b-49e7-98ec-2d1023beab4d.png)

reverse direction:

```R
linkVis(linkData = link,
        start = "start",
        end = "end",
        link.aescolor = "val",
        facet = TRUE,
        group = "grou",curvature = -0.5,yshift = -0.1)
```

![](https://files.mdnice.com/user/15573/4a40277c-32ec-4986-af7e-c3460e5bc9a2.png)

## facet plot

> if you have multiple groups with links, you can plot them with facet plot.

facet:

```R
# facet link
linkVis(linkData = link,
        start = "start",
        end = "end",
        link.aescolor = "grou",
        facet = TRUE,
        group = "grou")
```

![](https://files.mdnice.com/user/15573/c92b48e2-49ce-4efc-b1ca-61a446c898e3.png)

mapping with continues values:

```R
# mapping continues value
linkVis(linkData = link,
        start = "start",
        end = "end",
        link.aescolor = "val",
        facet = TRUE,
        group = "grou")
```

![](https://files.mdnice.com/user/15573/dd59b9b1-cb5e-41ca-a016-e15443a337e3.png)

some facet settings:

```R
# ajust facet settings
linkVis(linkData = link,
        start = "start",
        end = "end",
        link.aescolor = "val",
        facet = TRUE,
        group = "grou",
        facet.placement = "inside",
        facet.fill = "white",
        facet.text.angle = 0)
```

![](https://files.mdnice.com/user/15573/fec55b01-6708-471a-b7ee-48286f2bec2d.png)

## cases

let's combine with gene structure and bigwig track:

```R
load('bWData.Rda')

# combine track and link
track <- trackVis(bWData = bWData,
                  chr = "chr19",
                  region.min = min(link$start),
                  region.max = max(link$end),
                  show.legend = T)

# load gtf
library(rtracklayer)
gtf <- import('hg19.ncbiRefSeq.gtf',format = "gtf") %>%
  data.frame()

gene <-
  trancriptVis(gtf,
               Chr = "chr19",
               posStart = min(link$start),
               posEnd = max(link$end),
               arrowLength = 0.05,
               textLabel = 'gene_name',
               textLabelSize = 3,
               exonFill = 'black',
               arrowCol = 'grey80',
               exonWidth = 0.4,intronSize = 0.5,
               reverse.y = T,
               xAxis.info = F)

linkp <- linkVis(linkData = link,
                 start = "start",
                 end = "end",
                 link.aescolor = "val",
                 facet = TRUE,
                 group = "grou",
                 facet.fill = 'white',
                 facet.color = 'white',
                 facet.text.angle = 0,
                 curvature = 0.25,
                 line.size = 0.5,
                 xAixs.info = F)

# combine
track %>% insert_bottom(linkp,height = 0.5) %>%
  insert_bottom(gene)
```

![](https://files.mdnice.com/user/15573/19d4c6f3-ea39-4383-8ffe-6280474ed717.png)

# end

> if you have any advice or douts please leave words on:
>
> - **https://github.com/junjunlab/transPlotR/issues**.
