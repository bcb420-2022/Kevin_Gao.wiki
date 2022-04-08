For this homework, I downloaded the mesenchymal v.s. immunoreactive rank file, the genesets from the baderlab geneset and performed a non-thresholded differential expression analysis using GSEA with the following parameters:

- Maximum geneset size: 200
- Minimum geneset size: 15
- Geneset permutation

I ran GSEA directed from Java GUI it has provided. When the interface prompted that the analysis has successfully finished, I exported results in tsv format.

## 1. Explain the reasons for using each of the above parameters

**Choice of geneset**: I chose to use the Bader's Lab geneset since it was introduced in class. It was curated to remove all electronically inferred genes, so we will get only results that have been experimentally verified. It was updated frequently with previous versions archived. In this analysis, I used the compilation from March 1st, 2020 as specified in the instruction. This ensures a reproducible result.

**Max geneset size**: We should choose a smaller number to exclude the broad, generic, and non-descriptive terms.

**Min geneset size**: We also do not want to exclude the specific terms that are small or ones that are not necessarily well annotated.

**Geneset permutation**: Since we are using a ranked list as input, the order genes appear in each gene set can affect the enrichment score it gets. We want to minimize this effect by randomly permuting the genesets and repeating.


## 2. What is the top gene set returned for the Mesenchymal subtype? What is the top gene set returned for the Immunoreactive subtype? For each of the genesets answer the below questions

### Mesenchymal

Top gene set: HALLMARK_EPITHELIAL_MESENCHYMAL_TRANSITION

- Nominal Pvalue: 0.000
- ES: 0.86
- NES: 2.55
- FDR: 0.000
- Genes in leading edge: 144 genes
- Top Gene: FBN1

### Immunoreactive

Top gene set: HALLMARK_INTERFERON_ALPHA_RESPONSE

- Nominal Pvalue: 0.000
- ES: -0.86
- NES: -2.85
- FDR: 0.000
- Genes in leading edge: 80 genes
- Top Gene: PROCR