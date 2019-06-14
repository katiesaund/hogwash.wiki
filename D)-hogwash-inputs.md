# Input data
## Required data
### Phenotype
The required structure of the phenotype data object is a tab separated matrix. The rows of correspond to samples and should be ordered to match the tips of the phylogenetic tree. There should only be one column, which contains the phenotype data. The matrix should have both row names and column names. The row names must exactly match the tree’s tip labels. The phenotype can either be binary (0/1) or continuous. At this time hogwash does not support multiple categorical phenotypes (eg. ‘A’, ‘B’, & ‘C’). 

Discrete phenotype:  
|                  | Antibiotic_resistant |   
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
Ideally, continuous phenotype data would be normally distributed. If your data are not normal, please consider transforming them (e.g. log transform) prior to running your GWAS. 

### Genotype
The required structure of the genotype data object is a tab separated matrix. The rows correspond to samples and should be ordered to match the tips of the phylogenetic tree. The columns correspond to individual genotypes. The matrix should have both row names and column names. The row names must exactly match the tree’s tip labels. Genotypes can be SNPs (core genome) or genes (accessory genome). Genotypes must be coded a binary (0/1).  
  
Genotype:  
|                  | SNP_1 | SNP_2 | SNP_3 | SNP_4 | SNP_5 |         
|---------------|-----------|-----------|-----------|------------|-----------|      
| sample_1 | 0 | 1 | 1 | 0 | 0 |  
| sample_2 | 0 | 0 | 0 | 1 | 1 |  
| sample_3 | 1 | 0 | 0 | 1 | 0 |  
| sample_4 | 1 | 1 | 1 | 0 | 1 |  
   
### Phylogenetic tree
The phylogenetic tree should be rooted, but if not it will be rooted using the midpoint method. I recommend building your phylogenetic tree with an outgroup, root to the outgroup, and then removing the outgroup from the tree. 
<tree img, tips label sample_1 to sample_4 in that order>


## Optional data
### Grouping genotypes key
Hogwash allows the user to create ancestral reconstructions for individual genotypes, then condense them into meaningful groups. 

Requiring that an individual SNP occur in multiple lineages may be too stringent, but instead if all relevant SNPs from a gene are grouped together the power to identify convergent evolution will be increased because this grouping method could capture larger trends in functional impact at the gene level and a reduction in multiple testing. This method can be used for either grouping SNPs into genes or grouping genes or  into pathway. 

The required structure of the grouping genotypes key data object is a tab-separated matrix. Each row corresponds to one genotype. The first column must have the names of every genotype included in the genotype matrix. The second column must have a name for a group that the item in the 1st column belongs to. There do not need to be row names. The column names are used in output plots and therefore must be included. 
  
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
The default value is 10,000. Larger values make take prohibitively long to run.  
  
## False discovery rate  
The default value is 0.15.   
  
## Bootstrap confidence threshold  
The default value is 0.70 based on the value found in [Farhat et al’s 2013 Nature genetics paper](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC3887553/).  
  
## Annotation 
Need to (1) check that annotations still work. I haven’t used them in a long time. (2) know what format will work here. 
