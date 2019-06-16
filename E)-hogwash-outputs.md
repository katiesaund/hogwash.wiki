# Plots

## All three tests: 
Each test will return a .pdf with at least a manhattan plot of the genetic loci (x-axis) vs. the -ln(p-value) (y-axis). The horizontal red line is the threshold for significance, with significant loci appearing above the line. Only significant loci will be labeled.  
  
![](https://github.com/katiesaund/hogwash/blob/master/data/2019-06-16_fqR_roary_convergence_test.png)
  
## Binary phenotype test output
In cases where at least two loci were significant a heatmap will be created. Each column is a named genotype. Each row corresponds to an edge on the tree. The heatmap describes the genotype by edge. 1 (black) = transition edge. 0 (white) = non-transition edge. NA (grey) = low confidence (neither transition nor non-transition edge). 
There are either 3-4 annotations: 
Column annotations
-FDR corrected, -ln(p-value) (purple)
-Locus: whether or not the p-value is significant after multiple test correction. (Not significant in white, significant in blue)
-Optional: Number of genetic loci included in the group (only appears when genotype is grouped according to a user provided key)

### Row annotations: 
#### For Synchronous test only: 
Phenotype transition. 1 (dark green) = transition edge. 0 (light green) = not a transition edge. -1 (white) = NA. NA indicates that the edge is low confidence and therefore cannot be characterized as either transition or non-transition edge. 

##### For Convergence test only: 
Phenotype presence or absence. 1 (dark green) = present.  0 (light green) = absent. -1 (white) = NA. NA indicates that the edge is low confidence and therefore cannot be characterized as either present or absent. 

# .rda file
This rdata file contains multiple types of data objects. 
## Continuous phenotype output

## Binary phenotype output
### Synchronous .rda
### Convergence .rda


