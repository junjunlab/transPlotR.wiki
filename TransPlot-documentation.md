## Introduction

There are some packages to plot gene structures, for example [**ggbio**](https://bioconductor.org/packages/release/bioc/html/ggbio.html), [**ggtranscript**](https://github.com/dzhang32/ggtranscript)... But there are still some limitations for them. The **IGV** software provides a good visualization for gene multiple isoforms. If you want to plot **protein-coding** or **non-coding genes**, it seems a little bit difficult for you to draw with a lot of codes. Here I developed a small R package named [**transPlotR**](https://github.com/junjunlab/transPlotR) which makes gene structure visualization much easier. You can provide a little parameters to **trancriptVis** to make a plot with your own **GTF** files.

## Installation

```R
# install.packages("devtools")
devtools::install_github("junjunlab/transPlotR")
```

## Single gene

Let's see a **non-coding gene**:

```R
# load test data
data(gtf)

# non-coding gene
trancriptVis(gtfFile = gtf,
             gene = 'Xist')
```

![](https://files.mdnice.com/user/15573/7730ddcd-682e-487c-b156-ae8e9a7f0a85.png)

Plot **protein-coding** gene:

```R
# coding gene
trancriptVis(gtfFile = gtf,
             gene = 'Nanog')
```

![](https://files.mdnice.com/user/15573/63f870bd-640d-44cb-85cd-ff4bd1c4485d.png)

Change exon **fill color**:

```R
# change fill color
trancriptVis(gtfFile = gtf,
             gene = 'Nanog',
             exonFill = '#CCFF00')
```

![](https://files.mdnice.com/user/15573/2642abdc-ded9-4b04-9edf-0ffec0e37143.png)

Change **label size,color and position**:

```R
# change label size,color and position
trancriptVis(gtfFile = gtf,
             gene = 'Nanog',
             textLabelSize = 4,
             textLabelColor = 'red',
             relTextDist = 0)
```

![](https://files.mdnice.com/user/15573/bad3b60d-4af6-4b5d-98df-e83c8e1b7299.png)

Label with **gene_name**:

```R
# aes by gene name
trancriptVis(gtfFile = gtf,
             gene = 'Nanog',
             textLabel = 'gene_name')
```

![](https://files.mdnice.com/user/15573/03827ce5-c871-43b9-b484-ade07045b22d.png)

Fill **color by transcript**:

```R
# color aes by transcript
trancriptVis(gtfFile = gtf,
             gene = 'Tpx2',
             exonColorBy = 'transcript_id')
```

![](https://files.mdnice.com/user/15573/388e6838-1ecb-4969-b2de-5239481ca47d.png)

change **arrow color** and **type**:

```R
# change arrow color and type
trancriptVis(gtfFile = gtf,
             gene = 'Nanog',
             arrowCol = 'orange',
             arrowType = 'closed')
```

![](https://files.mdnice.com/user/15573/64a31cc1-baaa-47fc-b2f9-b3425f74e7dc.png)

If **no intron** a gene, we can change **arrow color** to visualize easily:

```R
# no intron gene and add arrow color
# change arrow color and type
trancriptVis(gtfFile = gtf,
             gene = 'Jun',
             textLabel = 'gene_name',
             arrowCol = 'white',
             arrowType = 'closed') +
  theme_void()
```

![](https://files.mdnice.com/user/15573/36490ba8-f3b2-487a-b86a-24607930f5fb.png)

Add **arrow numbers**:

```R
# add arrow breaks
trancriptVis(gtfFile = gtf,
             gene = 'Nanog',
             arrowCol = 'orange',
             arrowType = 'closed',
             arrowBreak = 0.1)
```

![](https://files.mdnice.com/user/15573/e5ff2200-2ab0-451b-a28a-16ed08324702.png)

If you want to visualize some **specific transcripts**, you only need to **supply transcript_id**:

```R
# draw specific transcript
p1 <- trancriptVis(gtfFile = gtf,
                   gene = 'Commd7')

p2 <- trancriptVis(gtfFile = gtf,
                   gene = 'Commd7',
                   myTranscript = c('ENSMUST00000071852','ENSMUST00000109782'))

# combine
cowplot::plot_grid(p1,p2,ncol = 2,align = 'hv')
```

![](https://files.mdnice.com/user/15573/e628d67d-14ea-43e9-9c8b-7971fb2680f5.png)

## Specific Arrow type

Here I develop **a new stype arrow** which can be drawn on plot. Maybe you have seen this in some papers.

Let's make a contrast:

```R
# add specific arrow
pneg <- trancriptVis(gtfFile = gtf,
                     gene = 'Gucy2e',
                     newStyleArrow = T)

ppos <- trancriptVis(gtfFile = gtf,
                     gene = 'Tex15',
                     newStyleArrow = T)

# combine
cowplot::plot_grid(pneg,ppos,ncol = 2,align = 'hv')
```

![](https://files.mdnice.com/user/15573/a64bf27e-e94e-4518-a57f-46c719a4e4dc.png)

We can also **remove normal arrows**:

```R
# remove normal arrow
trancriptVis(gtfFile = gtf,
             gene = 'Fat1',
             newStyleArrow = T,
             addNormalArrow = F)
```

![](https://files.mdnice.com/user/15573/4085c8e5-647f-4762-937c-ad444a8c3081.png)

As you can see, the specific arrow length is **proportional to each transcript length**, we can set to `the same length relative to the longest transcript`:

```R
# draw absolute specific arrow
trancriptVis(gtfFile = gtf,
             gene = 'Fat1',
             newStyleArrow = T,
             addNormalArrow = F,
             absSpecArrowLen = T)
```

![](https://files.mdnice.com/user/15573/19b459f0-908c-4970-9518-3c73be3d703c.png)

We can control **arrow color,size and position**:

```R
# change position size color and height
trancriptVis(gtfFile = gtf,
             gene = 'Fat1',
             newStyleArrow = T,
             addNormalArrow = F,
             speArrowRelPos = 0.5,
             speArrowLineSize = 1,
             speArrowCol = 'red',
             speArrowRelHigh = 3)
```

![](https://files.mdnice.com/user/15573/0a60caff-38cd-49ca-bc51-649482019296.png)

Besides we can draw **cicular plot with this new style arrow**:

```R
# circle plot with specific arrow
trancriptVis(gtfFile = gtf,
             gene = 'F11',
             newStyleArrow = T,
             addNormalArrow = F,
             circle = T,
             ylimLow = -2)
```

![](https://files.mdnice.com/user/15573/4ddeb13a-0210-4ba7-a9ca-d66619c87b5a.png)

Circle plot with absolute specific arrow:

```R
# circle plot with absolute specific arrow
trancriptVis(gtfFile = gtf,
             gene = 'F11',
             newStyleArrow = T,
             addNormalArrow = F,
             circle = T,
             ylimLow = -2,
             absSpecArrowLen = T)
```

![](https://files.mdnice.com/user/15573/e8c0dc3f-758c-40e8-afc1-75274ee131c5.png)

## Multiple gene structures

This package can **draw multiple genes structures** on plot, but you should `keep in mind`, multiple genes should **on the same chromosome** and **close to each other**. It does make sense with biological significance:

```R
# support multiple gene
# should on same chromosome and close to each other
trancriptVis(gtfFile = gtf,
             gene = c('Trmt6','Mcm8','Crls1','Lrrn4','Fermt1'),
             textLabel = 'gene_name')
```

![](https://files.mdnice.com/user/15573/a1fffffb-6b0d-4f9c-b43f-551deb91d475.png)

here shows the `IGV` plot with a little difference (because I use `ensembl GTF` file):

![](https://files.mdnice.com/user/15573/3c44e499-e243-40c2-ad3d-a66cfa0b992b.png)

**Color by gene** and **change arrow length**:

```R
# color by gene and change arrow length
trancriptVis(gtfFile = gtf,
             gene = c('Crls1','Fermt1'),
             textLabel = 'gene_name',
             exonColorBy = 'gene_name',
             newStyleArrow = T,
             speArrowRelLen = 1)
```

![](https://files.mdnice.com/user/15573/44a7b73b-9be9-4d6f-aedf-3924773fb734.png)

We can **collpase multiple isoforms into one**:

```R
# collapse gene
trancriptVis(gtfFile = gtf,
             gene = c('Trmt6','Mcm8','Crls1','Lrrn4','Fermt1'),
             textLabel = 'gene_name',
             collapse = T,
             relTextDist = 0.2)
```

![](https://files.mdnice.com/user/15573/d71b8f16-d322-41ab-9df7-8d60a9c44984.png)

## Plot with a given region

You can **give a specific range** including `chr`,`start` and `end`:

```R
# support plot at a given region
trancriptVis(gtfFile = gtf,
             Chr = 11,
             posStart = 69609973,
             posEnd = 69624790)
```

![](https://files.mdnice.com/user/15573/9eb3ce71-6ac5-4c55-a72e-f0c07de0e0ab.png)

## Circular plot

We can also draw gene structures with a **circular layout** format:

```R
# draw circle structure
trancriptVis(gtfFile = gtf,
             gene = 'Gucy2e',
             textLabelSize = 4,
             circle = T)
```

![](https://files.mdnice.com/user/15573/2524c55e-a2ea-4c61-aaa3-f5cfd81c015a.png)

Making **circle smaller**:

```R
# change circle small
trancriptVis(gtfFile = gtf,
             gene = 'Gucy2e',
             textLabelSize = 4,
             circle = T,
             ylimLow = 0)
```

![](https://files.mdnice.com/user/15573/90ba1737-54c4-49a0-8ff2-d792c2488eed.png)

Change circle **open angle**:

```R
# change circle angle
c1 <- trancriptVis(gtfFile = gtf,
             gene = 'F11',
             textLabelSize = 4,
             circle = T,
             ylimLow = 0,
             openAngle = 0)

c2 <- trancriptVis(gtfFile = gtf,
             gene = 'F11',
             textLabelSize = 4,
             circle = T,
             ylimLow = 0,
             openAngle = 0.2)

# combine
cowplot::plot_grid(c1,c2,ncol = 2,align = 'hv')
```

![](https://files.mdnice.com/user/15573/3e728603-4e45-4590-a953-6e6a5513c085.png)

Exon **fill color by transcript**:

```R
# chenge aes fill
trancriptVis(gtfFile = gtf,
             gene = 'Gucy2e',
             textLabelSize = 4,
             circle = T,
             ylimLow = 0,
             exonColorByTrans = T)
```

![](https://files.mdnice.com/user/15573/41b9f821-f918-4e2e-b9f0-1bdab7eb7b73.png)

Change **segment line color**:

```R
# change segment color
trancriptVis(gtfFile = gtf,
             gene = 'Gucy2e',
             textLabelSize = 4,
             circle = T,
             ylimLow = 0,
             exonColorByTrans = T,
             circSegCol = 'black')
```

![](https://files.mdnice.com/user/15573/2006343e-c572-46f2-ae51-f1d23f69b979.png)

Add gene name:

```R
# add gene name
trancriptVis(gtfFile = gtf,
             gene = 'Gucy2e',
             textLabel = 'gene_name',
             textLabelSize = 5,
             circle = T,
             ylimLow = 0,
             exonColorByTrans = T)
```

![](https://files.mdnice.com/user/15573/8fd3b1c2-9e18-4d9a-96ca-952ef594a3fb.png)

Remove **connect line**:

```R
# remove line
trancriptVis(gtfFile = gtf,
             gene = 'Gucy2e',
             textLabel = 'gene_name',
             textLabelSize = 5,
             circle = T,
             ylimLow = 0,
             exonColorByTrans = T,
             text_only = T)
```

![](https://files.mdnice.com/user/15573/94a3606a-1c47-4bb7-b968-19dfc3143ed6.png)

Draw **multiple genes**:

```R
# multiple gene
trancriptVis(gtfFile = gtf,
             gene = c('Pfn1','Eno3','Spag7'),
             textLabel = 'gene_name',
             textLabelSize = 2,
             circle = T,
             ylimLow = -5,
             text_only = T,
             circSegCol = 'grey80',
             exonColorByTrans = T)
```

![](https://files.mdnice.com/user/15573/74a92cc6-bead-4b2f-82ef-af008a781358.png)

Label with **transcript_name**:

```R
# textlabel with transcript_name
trancriptVis(gtfFile = gtf,
             gene = 'Gucy2e',
             textLabelSize = 4,
             circle = T,
             ylimLow = 0,
             textLabel = 'transcript_name',
             addNormalArrow = F,
             newStyleArrow = T)
```

![](https://files.mdnice.com/user/15573/b80bd29c-c654-470f-a6bb-7adc6e303f9c.png)

## Cross Distance and Chromosome

Imaging if you want to plot `multiple genes` which are **far away from each other** or **located on different chromosomes** which is not reasonable. Maybe you will get a strange figure, let's see three genes on the `top/middle/end` **chromosome 1**:

```R
# single plot
lapply(c('Camk1g','Daw1','Oprk1'), function(x){
  trancriptVis(gtfFile = gtf,
               gene = x,
               textLabel = 'gene_name')
}) -> plist

# combine
cowplot::plot_grid(plotlist = plist,ncol = 3,align = 'hv')
```

![](https://files.mdnice.com/user/15573/f04b11e5-68d4-432f-897d-284451ff4156.png)

If you supply these genes with vectors:

```R
# plot tegether
trancriptVis(gtfFile = gtf,
             gene = c('Camk1g','Daw1','Oprk1'),
             textLabel = 'gene_name')
```

![image](https://user-images.githubusercontent.com/64965509/178233546-4db8e744-a43b-4766-820f-a6415bcf0826.png)

It seems something wrong. Because their distance is to long, we can **facet by gene**:

```R
# facet by gene
trancriptVis(gtfFile = gtf,
             gene = c('Camk1g','Daw1','Oprk1'),
             facetByGene = T)
```

![image](https://user-images.githubusercontent.com/64965509/178234228-d812ec0e-ab2f-43e3-9bf7-14c1194d8156.png)


We can **remove normal arrow** and **add absolute arrow**:

```R
# add new arrow and remove normal arrow
trancriptVis(gtfFile = gtf,
             gene = c('Camk1g','Daw1','Oprk1'),
             facetByGene = T,
             newStyleArrow = T,
             absSpecArrowLen = T,
             speArrowRelLen = 0.1,
             addNormalArrow = F)
```

![image](https://user-images.githubusercontent.com/64965509/178233695-b6ffae74-cc2f-4d8a-a2fa-ef51c4e38cf0.png)

Plot **three chromosome genes**:

```R
# for different chromosome genes
# chr1:Camk1g chr2:Duox2 chr3:Ttll7
trancriptVis(gtfFile = gtf,
             gene = c('Camk1g','Duox2','Ttll7'),
             facetByGene = T)
```

![](https://files.mdnice.com/user/15573/6ba6f38f-6fd0-4920-83bd-1616d1f71362.png)

Good job!

## Relative position

As we can see, all figures were produced on the **genome positions**, sometimes you want to **compare different transcripts with relative length**, we can set each transcript `start(plus strand)/end(negtive strand)` as **0** to make them more comparable.

Set **forcePosRel = T**:

```R
# transform relative position
trancriptVis(gtfFile = gtf,
             gene = c('Camk1g','Daw1','Oprk1'),
             facetByGene = T,
             newStyleArrow = T,
             absSpecArrowLen = T,
             speArrowRelLen = 0.1,
             addNormalArrow = F,
             forcePosRel = T)
```

![image](https://user-images.githubusercontent.com/64965509/178267790-74b24f7d-8b1e-41b9-adbd-c69a8581bef1.png)

Ajusted with other parameters:

```R
# ajusted with facet parameters
trancriptVis(gtfFile = gtf,
             gene = c('Camk1g','Daw1','Oprk1'),
             facetByGene = T,
             newStyleArrow = T,
             absSpecArrowLen = T,
             speArrowRelLen = 0.1,
             addNormalArrow = F,
             forcePosRel = T,
             ncolGene = 1,
             scales = 'free_y',
             strip.position = 'left',
             textLabelSize = 2,
             exonColorBy = 'gene_name',
             textLabel = 'transcript_name',
             panel.spacing = 0)
```

![](https://files.mdnice.com/user/15573/a4739080-de90-4171-a8d6-427cee8afac6.png)

Circular plot:

```R
# cicular plot with relative position
trancriptVis(gtfFile = gtf,
             gene = 'Nanog',
             textLabelSize = 4,
             circle = T,
             ylimLow = 0,
             textLabel = 'transcript_name',
             addNormalArrow = F,
             newStyleArrow = T,
             exonColorBy = 'transcript_name',
             forcePosRel = T)
```

![image](https://user-images.githubusercontent.com/64965509/178267696-8ed8f0e2-6160-4613-a4f0-c45ff5f781c7.png)

## Reverse negtive strand

Here I supply a parameter to **control negtive strand direction** when you produce plot with **relative position settings**, `revNegStrand = T` can acheive this:

```R
# reverse negtive strand
trancriptVis(gtfFile = gtf,
             gene = c('Camk1g','Daw1','Oprk1'),
             facetByGene = T,
             newStyleArrow = T,
             absSpecArrowLen = T,
             speArrowRelLen = 0.1,
             addNormalArrow = F,
             forcePosRel = T,
             revNegStrand = T)
```

![](https://files.mdnice.com/user/15573/81fe7a9e-1d20-45e4-b021-885b67a899df.png)

We know **Camk1g** gene is located on the **negtive strand**, here we force it to be same as plus strand gene and the **new style arrow direction will also be changed**.

Let's see **another example**:

```R
# ajusted with facet parameters
p1 <- trancriptVis(gtfFile = gtf,
                   gene = c('Camk1g','Daw1','Oprk1'),
                   facetByGene = T,
                   newStyleArrow = T,
                   absSpecArrowLen = T,
                   speArrowRelLen = 0.1,
                   addNormalArrow = F,
                   forcePosRel = T,
                   ncolGene = 1,
                   scales = 'free_y',
                   strip.position = 'left',
                   textLabelSize = 2,
                   exonColorBy = 'gene_name',
                   textLabel = 'transcript_name',
                   panel.spacing = 0)

# reverse negtive strand
p2 <- trancriptVis(gtfFile = gtf,
                   gene = c('Camk1g','Daw1','Oprk1'),
                   facetByGene = T,
                   newStyleArrow = T,
                   absSpecArrowLen = T,
                   speArrowRelLen = 0.1,
                   addNormalArrow = F,
                   forcePosRel = T,
                   ncolGene = 1,
                   scales = 'free_y',
                   strip.position = 'left',
                   textLabelSize = 2,
                   exonColorBy = 'gene_name',
                   textLabel = 'transcript_name',
                   panel.spacing = 0,
                   revNegStrand = T)

# combine
cowplot::plot_grid(plotlist = list(p1,p2),ncol = 2,align = 'hv')
```

![](https://files.mdnice.com/user/15573/283cac9f-22a3-45cb-b2e7-3abde1b086d9.png)

> It seems that these different transcripts will be **more comparable** of multiple genes.

## End

More parameters refer to:

```R
?trancriptVis
```
