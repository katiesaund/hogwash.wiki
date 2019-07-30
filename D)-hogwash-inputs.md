# Input data
## Required data
### Phenotype
The required structure of the phenotype data object is a matrix. The rows correspond to samples and should be ordered to match the tips of the phylogenetic tree. There should only be one column, which contains the phenotype data. The matrix should have both row names and column names. The row names must exactly match the tree’s tip labels. The phenotype can either be binary (0/1) or continuous. At this time hogwash **does not** support multiple categorical phenotypes (eg. ‘A’, ‘B’, & ‘C’). 

Discrete phenotype:  

|                  | Antibiotic_resistance |   
|---------------|---------------------------|  
| sample_1 | 0 |   
| sample_2 | 0 |   
| sample_3 | 1 |  
| sample_4 | 1 |  

Continuous phenotype:  

|                  | Toxin_production |   
|---------------|-------------------------|  
| sample_1 | 0.10 |   
| sample_2 | 1.20 |   
| sample_3 | 0.05 |  
| sample_4 | 2.70 |    

Ideally, continuous phenotype data would be normally distributed. If your data are not normal, please consider transforming them (e.g. log transform) prior to running hogwash. 

### Genotype
The required structure of the genotype data object is a matrix. The rows correspond to samples and should be ordered to match the tips of the phylogenetic tree. The columns correspond to individual genotypes. The matrix should have both row names and column names. The row names must exactly match the tree’s tip labels. Genotypes can be SNPs (core genome), genes (accessory genome) or other types (indels, pathways, etc...). Genotypes must be coded a binary (0/1).  
  
Genotype:  

|                  | SNP_1 | SNP_2 | SNP_3 | SNP_4 | SNP_5 |         
|---------------|-----------|-----------|-----------|------------|-----------|      
| sample_1 | 0 | 1 | 1 | 0 | 0 |  
| sample_2 | 0 | 0 | 0 | 1 | 1 |  
| sample_3 | 1 | 0 | 0 | 1 | 0 |  
| sample_4 | 1 | 1 | 1 | 0 | 1 |  
   
### Phylogenetic tree
The phylogenetic tree should be rooted, but if not the tree will be rooted using the midpoint method. The tree must be fully bifurcating. I recommend building your phylogenetic tree with an outgroup, root using the outgroup, and then remove the outgroup prior to running hogwash. 
![phylogenetic tree](https://github.com/katiesaund/hogwash/blob/master/inst/wiki_images/tree_for_wiki.jpg)  
  

## Optional data
### Grouping genotypes key
hogwash allows the user to create ancestral reconstructions for individual genotypes and then condense them into meaningful groups. 

Requiring that an individual SNP occur in multiple lineages may be too stringent, but instead if all relevant SNPs from a gene are grouped together the power to identify convergent evolution will be increased because this grouping method could capture larger trends in functional impact at the gene level and a reduce the multiple testing correction burden. Use cases for this method could be to group SNPs into genes or genes into pathways. 

The required structure of the grouping genotypes key data object is a matrix. Each row corresponds to one genotype. The first column must have the names of every genotype included in the genotype matrix. The second column must have a name for a group to which the item in the first column belongs. Row names are not required. The column names are used in output plots and therefore must be included. 
  
|  SNP   | GENE     |           
|----------|--------------|      
|SNP_1 | GENE_A |    
|SNP_2 | GENE_A |  
|SNP_3 | GENE_B |  
|SNP_4 | GENE_C |   
|SNP_5 | GENE_A |   
|SNP_6 | GENE_D |   
|SNP_7 | GENE_D |   
  
## Permutation number  
The default value is 10,000. Larger values may take prohibitively long to run.  
  
## False discovery rate  
The default value is 0.15.   
  
## Bootstrap support value confidence threshold  
The default value is 0.70 based on the value found in [Farhat et al’s 2013 Nature genetics paper](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC3887553/). However, think carefully about the bootstrap confidence threshold you choose. For example, IQ-TREE is an increasingly popular method by which to create phylogenetic trees. The ultrafast bootstrap (UFBOOT) support values are not the same as normal bootstrap support values. UFBOOT support values are only considered high confidence for >= 0.95. [IQ-TREE FAQ SECTION: see question 'How do I interpret ultrafast bootstrap (UFBoot) support values?'](http://www.iqtree.org/doc/Frequently-Asked-Questions)

Next: the [hogwash outputs](https://github.com/katiesaund/hogwash/wiki/E\)-hogwash-outputs).