## Compilation

I have a written script to dynamically locate the GSEA cli. For this to work, place the GSEA folder in the user's home directory.

```r
## function that reports that GSEA does not exists and terminate the knitting of the current notebook
reportGseaDNE <- function() {
  print("GSEA not found")
  knitr::knit_exit()
}
# check if GSEA directory exists
if (folderExists_wildcard("GSEA_*", "~")) {
  # get the GSEA installation (version independent)
  gsea_dir = list.dirs("~", recursive = FALSE)[grep("GSEA_*", list.dirs("~", recursive = FALSE))]
  if (length(gsea_dir) > 0) {
    gsea_path = file.path(gsea_dir[1], "gsea-cli.sh")
    # if the shell script exists, then execute GSEA command
    if (file.exists(gsea_path)) {
      run_gsea(
        gsea_jar = gsea_path,
        rnk = file.path(getwd(), "CBD_vs_Veh_ranks.rnk"),
        gmx = file.path(getwd(), "gmt", "Human_GOBP_AllPathways_no_GO_iea_April_01_2022_symbol.gmt"),
        nperm = 1000,
        max_termsize = 200,
        min_termsize = 15,
        out_dir = file.path(getwd(), "gsea_out"),
        rpt_label = "CBD_vs_Veh_GSEAAnalysis")
    }
    else
      reportGseaDNE()
  } else
    reportGseaDNE()
  
} else {
  reportGseaDNE()
}
```

## Mechanism Proposed by Original Authors

> One mechanism contributing to the antiviral activity of CBD is the induction of the interferon pathway both directly and indirectly following activation of the host immune response to the viral pathogen. Interferons have been tested clinically as potential treatments for COVID-19 (30). When hyperactivated by severe ER stress, IRE1α’s RNase activity leads to the endonucleolytic decay of many ER-localized mRNAs [regulated IRE-1 dependent decay (RIDD)] and subsequent activation of RIG-I (retinoic acid-inducible gene I) and interferons (18). Although SARS-CoV-2 induces the kinase activity of IRE1α, it does not activate its RNase activity as monitored by XBP1 splicing. Thus, the RNase activity of IRE1α induced by CBD can potentially account for both the degradation of viral RNA and the induction of interferons by the RNA fragments. Further investigation will be required to determine whether both antiviral effects of CBD are linked to the ER stress response. CBD also suppresses cytokine activation in response to viral infection, reducing the likelihood of immune cell recruitment and subsequent cytokine storms within the lungs and other affected tissues. These results complement previous findings suggesting that CBD suppresses cytokine production in recruited immune cells such as macrophages (31). Thus, CBD has to the potential not only to act as an antiviral agent at early stages of infection but also to protect the host against an overactive immune system at later stages.

from Nguyen et al.

We will focus on pathways related to ER stress response and pathways involving IRE1α. IRE1α is also known as ERN1, which is their HGNC identifier.

## Network Analysis

What is a good way to present a large and complicated network? In my report, I presented the overall network structure with a zoomed-in view of details of the part of the network that I will be focusing on in the upcoming sections.

For pathway analysis, I tried using the built-in analysis tool provided by Reactome. How does that differ from the analyses that we have done in this course?


For the second method for pathway analysis, I imported the pathway from Reactome and imported the normalized expression data created in previous assignments (first exported to CSV format) into Cytoscape. I overlayed the logFC and p-value on the pathway diagram. In the beginning, I was unsure how I can do this other than entering the values manually in Cytoscpae. I also tried using AutoAnnotate to annotate the p-values, but it seems that AutoAnnotate does not support annotating using values from an imported table (attributes that are not an intrinsic property of the network). Eventually, I managed to automate this using CyREST through RCy3.

```r
nodes <- RCy3::getAllNodes()
attrib_table <- RCy3::getTableColumns()
for (n in nodes) {
  npos = RCy3::getNodePosition(node.names = n)
  attrib = attrib_table[attrib_table$name == n,]
  if (!is.null(attrib$logFC)) {
    RCy3::addAnnotationText(text = sprintf("logFC = %.2f", attrib$logFC), x.pos = npos$x_location, y.pos = npos$y_location)
    RCy3::addAnnotationText(text = sprintf("p = %.2g", attrib$PValue), x.pos = npos$x_location, y.pos = npos$y_location + 12)
  }
}
```

The RESTful API manual over Swagger was quite helpful.

To get the coloring working (coloring nodes by logFC), I just went to Style, chose a color palette, and selected continuous mapping from logFC to the color gradient.