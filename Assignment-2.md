In this assignment, we took the normalized data from assignment 1 and performed differential gene expression and overrepresentation analysis.

# Dataset information
We took the RNASeq data from the publication *Cannabidiol inhibits SARS-COV-2 replication and promotes the host innate immune response* by Nguyen et al., cleaned the data, performed normalization, gene identifier mapping, and some additional preliminary analysis on the dataset. As suggested by the title, the authors of the publication studied the effects of cannabidiol on SARS-CoV-2 replication and host's immune response. The authors hypothesized and concluded that cannabidiol inhibits SARS-CoV-2 replication by up-regulating the host IRE1α ribonuclease endoplasmic reticulum (ER) stress response and interferon signaling pathways. The experiment conditions from in the dataset can be categorized into

- Infection with SARS-CoV-2, no treatment
- Infection with SARS-CoV-2, treatment with Cannabidiol
- No infection, no treatment
- No infection, treatment with Cannabidiol

with 3 replicates for each test condition.

# Normalization & Identifier Mapping

Normalization and identifier mapping were done in the previous assignment using edgeR and Biomart, respectively.

# Differential Gene Expression

We used edgeR for differential gene expression analysis. edgeR is specifically designed for RNASeq data. We are using the BH correction and quasi-likelihood model.

We used Benjamini-Hochberg since it is less stringent. Bonferroni is more stringent and will limit the number of hits we get. Since we want to get a reasonable amount of results for our downstream analysis and do not need to worry about the cost concern of actually testing differential expression using assays, it is better to use a less stringent correction. 

However, after fitting the model, I noticed that we got a massive amount of differentially expressed genes, even after correction. This is not preferable since this can increase the noise, making it harder to get meaningful terms in the overrepresentation analysis. I first lowered the threshold p-value to 0.01. However, we still get around 4000 differentially expressed genes.

Because of this, we added another restriction so that only genes with a log fold change greater than 1.5 can be included. This makes sure that only highly differentially expressed genes are included (i.e. highly upregulated and downregulated). It seems that this is sometimes done in practice as well. I would like to learn more about if there is any supporting evidence of this.

```r
qlf_diff_exp$table$PValue < 0.01 & abs(qlf_diff_exp$table$logFC) > 1.5
```

With this more stringent restriction, we get 442 significantly differentially expressed genes, which we use for the downstream analyses.

# Gene Enrichment Analysis

Gene enrichment analysis is carried out using g:profiler. The original authors used Metascape. But since g:profiler is taught in class and has more or less the same data sources as Metascape, I decided to use g:profiler for this assignment. If time permits, I will also perform the same analysis using Metascape and see if I get different results, but I doubt it would change the results too drastically since my results more or less agree with the results from the original publication.

Recall that we want the more specific terms instead of too generic terms, so we set the max term size to 500. I found that 500 is a good number because it removes the terms with very high size, but without removing too many terms that give us meaningful insights. For example, the top term associated with the upregulated genes after applying the threshold is "response to endoplasmic reticulum stress", which has a term size of 228. This means it would not have been included if we had used a more stringent threshold, say 200.

# Closing Remarks

The results from the gene enrichment analysis agrees with the results found by the authors of the paper, which is that genes associated with ER stress response are upregulated in cells treated with CBD. However, another claim that this is associated with SARS-CoV-2 cannot be verified solely based on RNASeq analysis, and the original author did not provide any additional evidence besides a statistical analysis from COVID testing data. One thing that I did notice is that from the heatmap, it is clear that infected cells not treated with CBD also has a different gene expression pattern from healthy cells without CBD treatment. So, it is also worth looking into what genes might be up and downregulated in a cell infected by SARS-CoV-2. This requires us to change the contrast column into `infection_status` when creating the design matrix and fitting the model.