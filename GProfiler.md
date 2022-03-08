## 1. What is the top term returned in each data source?

| Data Source               | Top Term              | Term ID |
| -----------               | -----------           |----------- 
| GO biological process     | Immune response       | GO:0002376 |
| Reactome                  | Immune system         | REAC:R-HSA-168256 |
| WikiPathways              | TYROBP causal network in microglia   | WP:WP3945 |

## 2. How many genes are in each of the above genesets returned? (hint, in the Detailed results tab of g:profiler results if you click on the arrows next to the stats heading you will be able to see the number of genes in a term, number of genes in your query and number of genes in your query that are also in your term)

| Data Source               | Top Term               | Genes in the geneset |
| -----------               | -----------            |----------- 
| GO biological process     | Immune system response | 287 |
| Reactome                  | Immune system          | 218 |
| WikiPathways              | TYROBP causal network in microglia    | 27 |

## 3. How many genes from our query are found in the above genesets?

| Data Source               | Top Term               | Query genes found |
| -----------               | -----------            |----------- 
| GO biological process     | Immune system response | 424 |
| Reactome                  | Immune system          | 331 |
| WikiPathways              | TYROBP causal network in microglia    | 286 |

## 4. Change g:profiler settings so that you limit the size of the returned genesets. Make sure the returned genesets are between 5 and 200 genes in size. Did that change the results?

Yes. The top genesets without limiting the size has term size in the thousands (for both GO and Reactome). Those are broad and generic terms encompassing many genes. By changing the size limit to 200, we can have some more specific and descriptive. After limiting the geneset size to 5~200, the top term from GO is "antigen processing and presentation" and the top term from GO is "immunoregulatory interactions between a Lymphoid and a non-Lymphoid cell".

## 5. Which of the 4 ovarian cancer expression subtypes do you think this list represents?

This list most likely represents the Immunoreactive subtype as the top terms are all associated with immune response processes.

## 6. Bonus: The top gene returned for this comparison is TFEC (ensembl gene id:ENSG00000105967). Is it found annotated in any of the pathways returned by g:profiler for our query? What terms is it associated with it g:profiler?