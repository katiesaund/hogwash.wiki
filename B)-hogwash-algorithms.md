# How hogwash works   
This package reads in one phenotype (either continuous or binary), a matrix of binary genotypes, and a phylogenetic tree. Given these inputs it performs an ancestral reconstruction of that phenotype and each genotype. The ancestral reconstructions are used to perform one of several tests to associate the the genotypes with the phenotype. The three test options: 

1. Continuous  
2. Synchronous  
3. Convergence  
  
Once a test finishes running it returns (i) p-values for all genotypes tested, (ii) a manhattan plot of those p-values; if any of the genotypes tested were significant associated with the phenotype after FDR correction it also returns (iii) a list of significant hits and (iv) figures of the genotype & phenotype reconstructions on the tree.  

### A note on nomenclature: 
#### Talking about phylogenetic trees: 
![phylogenetic tree](https://github.com/katiesaund/hogwash/blob/master/dummy_data/tree_with_nomenclature_for_wiki.png)
  
Nodes: bifurcation points   
Tips: termini  
Edges: the line defined by two nodes  

#### Convergent evolution vs parallel evolution:
While convergent evolution and parallel evolution have specific meanings, those definitions are often confused and hard to disentangle. I’ve found that the nuanced differences between convergent and parallel evolution are frequently lost in conversation. For the purposes of this software package, I prefer to call all episodes of independent evolution of a trait "convergence." 

## Continuous test (input: continuous phenotype)
### Does the phenotype change more than expected on genotype transition edges than on genotype non-transition edges?
Genotype transitions are defined as any edge where the parent node and child node are not equal. 

| Genotype edge type | parent node value | child node value |   
|-|-|-|
| Transition | wild type (0) | mutant (1) |  
| Transition | mutant (1) | wild type (0) |  
| Non-transition | wild type (0) | wild type (0) |  
| Non-transition | mutant (1) | mutant (1) |  

The absolute value of the phenotype change on each edge is measured. Then the distributions of the delta phenotype on genotype transition edges versus non-transition edges are compared.  

![continuous algorithm](https://github.com/katiesaund/hogwash/blob/master/dummy_data/continuous_algorithm_demo.png)
Left panel: the delta phenotype is noticeably higher on transition edges (purple), suggesting an association between a change in the genotype and a change in the phenotype. Right panel: the two delta phenotype distributions are nearly identical, suggesting the genotype transitions are not associated with phenotype changes.    

The two phenotype distributions are compared using a two-sample Kolmogorov–Smirnov (KS) test. The test's output, the KS test statistic, is recorded. Then a permutation test is performed wherein the classification of each edge as a genotype transition or non-transition edge is randomized. The KS test is repeated on the permuted data. An empirical p-value is calculated based on the observed vs. permuted KS test statistics. 

## Synchronous test (input: binary phenotype)
This test is an extension of PhyC (see below), but with the goal of decreasing false positive by requiring more stringent association between the genotype and phenotype. This test answers the question ‘Do genotype transitions occur more often than expected on phenotype transition edges than on phenotype non-transition edges?’ Unlike in PhyC genotype transitions are defined as any edge where the parent node and child node are not equal: wild type (0) to mutant (1) or vice versa: mutant (1) to wild type (0). Phenotype transitions are defined similarly: any edge where the parent node and child node are not equal. 

## Convergence test (input: binary phenotype)
This test is an implementation of the PhyC algorithm described in [Farhat et al’s 2013 Nature genetics paper](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC3887553/). This test answers the question ‘Does the genotype transition from wild type to mutant more often than expected by chance on phenotype present (1) edges than phenotype absent (0) edges?’ If a genotype mutates more often on tree edges with the phenotypic trait of interest, there is a positive correlation between the genotype mutation and the phenotype. This approach controls for population structure by requiring the overlap of the phenotype with the genotype transition, rather than the overlap of the phenotype presence with genotype presence (1). 


Comparing the three tests: 

|                  | Phenotype | Genotype | Question|  
|---------------|----------------|---------------|-------------| 
| Continuous | Continous. Absolute value of phenotype change on each edge.  | Transition edges: node unequal. Non-transition edges: nodes equal. | Does the phenotype change more than expected on genotype transition edges than on genotype non-transition edges?| 
| Synchronous | Discrete. Transition edges: nodes unequal. Non-transition edges: nodes equal. | Transition edges: nodes unequal. Non-transition edges: nodes equal. | Do genotype transitions occur more often than expected on phenotype transition edges than on phenotype non-transition edges? |   
| Convergence | Discrete. Ancestral reconstruction edge value: phenotype is 1 or 0. | Transition edges: parent node == 0 & child node == 1 | Does the genotype transition from wild type (0) to mutant (1) more often than expected by chance on phenotype present (1) edges than phenotype absent (0) edges? |  

   

