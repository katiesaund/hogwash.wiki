# Plots

## All three tests: 
Each test will return a .pdf with at least a manhattan plot of the genetic loci (x-axis) vs. the -ln(p-value) (y-axis). The horizontal red line is the threshold for significance, with significant loci appearing above the line. Only significant loci will be labeled.  
  
![](https://github.com/katiesaund/hogwash/blob/master/inst/wiki_images/2019-06-16_fqR_roary_convergence_test.png)

## Continuous test output plots: for only significant hits
### Phenotype
The ancestral reconstruction of the continuous phenotype. 
![ancestral reconstruction of continuous phenotype](https://github.com/katiesaund/hogwash/blob/master/inst/wiki_images/continuous_phenotype_ancestral_reconstruction.png)

### Genotype
Ancestral reconstruction of the genotype on the tree and the tree with the transition edges identified. 
![genotype transition tree](https://github.com/katiesaund/hogwash/blob/master/inst/wiki_images/Genotype_transitions.png)

### Change in phenotype on each edge. 
4 plots to describe the change of phenotype on tree edges.

1. Histogram of phenotype change on all tree edges and only on high confidence edges.  
2. Histogram of the absolute value in the change of the phenotype on genotype transition edges vs. genotype non-transition edges.  
![histogram](https://github.com/katiesaund/hogwash/blob/master/inst/wiki_images/delta_phenotype_by_edge_type.png)
3. Histogram of the raw value in the change of the phenotype on genotype transition edges vs. genotype non-transition edges. 
4. The observed KS test statistic with the null distribution of KS test statistics derived from the permutations.  
![KS null distribution](https://github.com/katiesaund/hogwash/blob/master/inst/wiki_images/KS_null_distribution.png)

### 
In cases where at least two loci were significant a heat map will be created. Each column is a named genotype. Each row corresponds to an edge on the tree. The heat map describes the genotype by edge. 1 (black) = transition edge. 0 (white) = non-transition edge. NA (grey) = low confidence (neither transition nor non-transition edge).  
![](https://github.com/katiesaund/hogwash/blob/master/inst/wiki_images/ordered_by_tree_edge.png)
  
## Binary phenotype test output plots
In cases where at least two loci were significant a heat map will be created. Each column is a named genotype. Each row corresponds to an edge on the tree.  

The heat map describes the genotype by edge:  

- 1 (black) = transition edge  
- 0 (white) = non-transition edge  
- NA (grey) = low confidence 

### Column annotations:  

- FDR corrected, -ln(p-value) (purple)
- Locus: whether or not the p-value is significant after multiple test correction. (Not significant in white, significant in blue)
- Optional: Number of genetic loci included in the group (only appears when genotype is grouped according to a user provided key)

### Row annotations: 

#### Synchronous Test 
* Phenotype transition  
  * 1 (dark green) = transition edge  
  * 0 (light green) = not a transition edge  
  * -1 (white) = NA. NA indicates that the edge is low confidence and therefore cannot be characterized as either transition or non-transition edge.  

![heat map summary](https://github.com/katiesaund/hogwash/blob/master/inst/wiki_images/synchronous_grouped_genotype_summary_heatmap.png)

For each significant locus three plots are created: 

1. Phenotype transitions  
![](https://github.com/katiesaund/hogwash/blob/master/inst/wiki_images/synchronous_phenotype_transitio.png)  
2. Genotype transitions  
![](https://github.com/katiesaund/hogwash/blob/master/inst/wiki_images/synchronous_genotype_transition.png)
3. Synchronicity of genotype transition and phenotype transitions with the null distribution generated from the permutations.  
![](https://github.com/katiesaund/hogwash/blob/master/inst/wiki_images/synchronous_null_distribution.png)

##### PhyC: 

* Phenotype presence or absence   
    * 1 (dark green) = present   
    * 0 (light green) = absent  
    * -1 (white) = NA. NA indicates that the edge is low confidence and therefore cannot be characterized as either present or absent.  

For each significant locus three plots are created: 

1. Phenotype ancestral reconstruction  
![](https://github.com/katiesaund/hogwash/blob/master/inst/wiki_images/phenotype_binary_reconstruction.png)
2. Genotype transition   
![](https://github.com/katiesaund/hogwash/blob/master/inst/wiki_images/convergence_genotype_reconstruction.png)
3. Convergence of genotype transition (0 &rightarrow; 1) and phenotype presence (1) with the null distribution generated from the permutations.  
![](https://github.com/katiesaund/hogwash/blob/master/inst/wiki_images/convergence_null_distribution.png)


# .rda file
This rdata file contains multiple types of data objects. 
## Continuous phenotype output (Continuous Test) 
- `hogwash_continuous$log` A description of your R environment  
- `hogwash_continuous$no_convergence_genotypes` A character vector with the names of genotypes excluded from both ancestral reconstruction and testing. These genotypes were excluded because either the genotype was absent in all or all but 1 samples or was present in all or all but 1 sample.  
- `hogwash_continuous$hit_pvals` The FDR corrected p-value for each genotype tested.   
- `hogwash_continuous$sig_pvals` The FDR corrected p-value for only genotypes significantly associated with the genotype.  
- `hogwash_continuous$hi_confidence_transition_edge` A list of numeric vectors. Each vector corresponds to the a tested genotype. The vectors are ordered by tree edges. High confidence genotype transition edges are indicated by 1, low confidence by 0.  
- `hogwash_continuous$num_hi_conf_transition_edge` Named numeric vector with the total number of high confidence genotype transition edges for the respective genotype.  
- `hogwash_continuous$dropped_genotypes` A character vector with the names of genotypes removed from testing because they did not have at least two high confidence genotype transition edges.  
- `hogwash_continuous$genotype_transition_edge` Matrix. Rows correspond to tree edges. Columns correspond to tested genotypes. Encoding: 
  - 0 == not a transition edge  
  - 1 == transition edge where parent node is 0 and child node is 1  
  - -1 == transition edge where parent node is 1 and child node is 0  
  - NA == low confidence edge     
- `hogwash_continuous$phenotype_transition_edges` Matrix. Rows correspond to tree edges. Values are the absolute change in the phenotype on that tree edge.  
- `hogwash_continuous$delta_pheno_table` A list of names matrices. Each tested genotype has a matrix that describes the sum of the absolute value in phenotype change on each of the following types of tree edges: genotype 0 &rightarrow; 1, genotype 1 &rightarrow; 0, and no change in genotype (either 0 &rightarrow; 0 or 1 &rightarrow; 1).  
Example:  
 
| | sum(\|delta phenotype\|) |
| - | - |
|geno_parent_0_child_1  |                 0.88|
|geno_parent_1_child_0  |                 0.00|
|geno_no_change |                        80.08|


- `hogwash_continuous$delta_pheno_list` A list of named lists. Each sublist corresponds to one tested genotype. The sublist has three numeric vectors: `$geno_parent_0_child_1`, `$geno_parent_1_child_0`, and `hogwash_continuous$geno_no_change.` Each value in the vector the is absolute value of phenotype change for an edge of that category. The edge values are not in any particular order. 

## Binary phenotype output (both Synchronous & PhyC) 
The prefix will be either hogwash_synchronous or hogwash_phyc, as appropriate. 

- `$log` A description of your R environment  
- `$no_convergence_genotypes` A character vector with the names of genotypes excluded from both ancestral reconstruction and testing. These genotypes were excluded because either the genotype was absent in all or all but 1 samples or was present in all or all but 1 sample.  
- `$contingency_table` A list of matrices. Each tested genotype has a corresponding contingency table.  
  - Synchronous: Relationship between the genotype not/transition and phenotype not/transition on each tree edge.   
  - Continuous: Relationship between the genotype not/transition and phenotype presence/absence on each tree edge.   
- `$hit_pvals` The FDR corrected p-value for each genotype tested.   
- `$sig_pvals` The FDR corrected p-value for only genotypes significantly associated with the genotype.  
- `$hi_confidence_transition_edge` A list of numeric vectors. Each vector corresponds to the a tested genotype. The vectors are ordered by tree edges. High confidence genotype transition edges are indicated by 1, low confidence by 0.  
- `$num_hi_conf_transition_edge` Named numeric vector with the total number of high confidence genotype transition edges for the respective genotype.  
- `$dropped_genotypes` A character vector with the names of genotypes removed from testing because they did not have at least two high confidence genotype transition edges.  