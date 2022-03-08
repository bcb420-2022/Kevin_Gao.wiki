## 1. What is the top term returned in each data source?

| Data Source               | Top Term              | Term ID |
| -----------               | -----------           |----------- 
| GO biological process     | Immune response       | GO:0006955 |
| Reactome                  | Immune system         | REAC:R-HSA-168256 |
| WikiPathways              | Allograft Rejection   | WP:WP2328 |

## 2. How many genes are in each of the above genesets returned? (hint, in the Detailed results tab of g:profiler results if you click on the arrows next to the stats heading you will be able to see the number of genes in a term, number of genes in your query and number of genes in your query that are also in your term)

| Data Source               | Top Term              | Genes in the geneset |
| -----------               | -----------           |----------- 
| GO biological process     | Immune response       | 251 |
| Reactome                  | Immune system         | 218 |
| WikiPathways              | Allograft Rejection   | 31 |

## 3. How many genes from our query are found in the above genesets?

| Data Source               | Top Term              | Query genes found |
| -----------               | -----------           |----------- 
| GO biological process     | Immune response       | 424 |
| Reactome                  | Immune system         | 331 |
| WikiPathways              | Allograft Rejection   | 286 |

## 4.Change g:profiler settings so that you limit the size of the returned genesets. Make sure the returned genesets are between 5 and 200 genes in size. Did that change the results?

## 5. Which of the 4 ovarian cancer expression subtypes do you think this list represents?

## 6.Bonus: The top gene returned for this comparison is TFEC (ensembl gene id:ENSG00000105967). Is it found annotated in any of the pathways returned by g:profiler for our query? What terms is it associated with it g:profiler?