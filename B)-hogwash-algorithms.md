# How hogwash works   
## Continuous phenotype  

This package reads in one phenotype phenotype (either continuous or binary), a matrix of binary genotypes, and a phylogenetic tree. Given these inputs it performs an ancestral reconstruction of that phenotype and each genotypes. The ancestral reconstructions are used to perform one of several tests to associate the presence/absence of the genotypes with the phenotype. The three test options: 1. Continuous, 2. Synchronous, and 3. Convergence (tests are described in detail below). Once the test finishes running it returns (i) p-values for all genotypes tested, (ii) a manhattan plot of those p-values; if any of those genotypes tested were significant after FDR correction it also returns (iii) a list of significant hits and (iv) figures of the genotype & phenotype reconstructions on the tree.  

### Continuous test  
This test extends GWAS to a continuous phenotype. This test answers the question ‘Does the phenotype change more than expected on genotype transition edges than on genotype non-transition edges?’ Genotype transitions are defined as any edge where the parent node and child node are not equal: wild type (0) to mutant (1) or vice versa: mutant (1) to wild type (0). Phenotype “transitions” are ignored because with a continuous phenotype most parent node values differ from the child node value. Instead of using phenotype “transition” as a metric, this method calculates the absolute value change for the phenotype on each tree edge. 

## Discrete phenotype  
### Synchronous test  
This test is an extension of PhyC (see below), but with the goal of decreasing false positive by requiring more stringent association between the genotype and phenotype. This test answers the question ‘Do genotype transitions occur more often than expected on phenotype transition edges than on phenotype non-transition edges?’ Unlike in PhyC genotype transitions are defined as any edge where the parent node and child node are not equal: wild type (0) to mutant (1) or vice versa: mutant (1) to wild type (0). Phenotype transitions are defined similarly: any edge where the parent node and child node are not equal. 

### Convergence test
This test is an implementation of the PhyC algorithm described in [Farhat et al’s 2013 Nature genetics paper](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC3887553/). This test answers the question ‘Does the genotype transition from wild type to mutant more often than expected by chance on phenotype present (1) edges than phenotype absent (0) edges?’ If a genotype mutates more often on tree edges with the phenotypic trait of interest, there is a positive correlation between the genotype mutation and the phenotype. This approach controls for population structure by requiring the overlap of the phenotype with the genotype transition, rather than the overlap of the phenotype presence with genotype presence (1). 


Comparing the three tests: 

|                  | Phenotype | Genotype | Question|  
|---------------|----------------|---------------|-------------| 
| Continuous | Continous. Absolute value of phenotype change on each edge.  | Transition edges: node unequal. Non-transition edges: nodes equal. | Does the phenotype change more than expected on genotype transition edges than on genotype non-transition edges?| 
| Synchronous | Discrete. Transition edges: nodes unequal. Non-transition edges: nodes equal. | Transition edges: nodes unequal. Non-transition edges: nodes equal. | Do genotype transitions occur more often than expected on phenotype transition edges than on phenotype non-transition edges? |   
| Convergence | Discrete. Ancestral reconstruction edge value: phenotype is 1 or 0. | Transition edges: parent node == 0 & child node == 1 | Does the genotype transition from wild type (0) to mutant (1) more often than expected by chance on phenotype present (1) edges than phenotype absent (0) edges? |  

   

