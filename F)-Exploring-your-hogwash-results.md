Sometimes running hogwash can lead to an a large number of results. This page will provide some suggestions for dissecting these results. 

### Plot all of your variants: P-value vs. epsilon

### Use the raw P-value to adjust the P-value with your preferred method

### Highly significant variants with low convergence may be due to high beta<sub>genotype</sub>
We expect a positive correlation between the -log(P-value) and epsilon for the variants tested. Sometimes variants clearly buck this trend (red genotypes on the plot below). 

In our own data we find that some variants with relatively high beta<sub>genotype</sub> are highly significant but have very low epsilon values. The red genotypes from the previous plot are shown again here in red.  

We've observed that some of these variants are highly dispersed on the tree (following White Noise or even over dispersed) and as a result can have fairly low confidence ancestral reconstructions so their reconstruction is limited to a very shallow portion of the tree. In the following tree illustrating genotype transitions for one such genotype notice that much of the tree is low confidence (grey edges). 

In effect, the restriction of the reconstruction to the tips of the tree and other very recent edges means that genotype transition edges may be found on only very short tree edges. As a result of these short edge length genotype transitions in addition to the presence some moderately long non-transition edges in the reconstruction the sampling method of the permutation step will result in a highly significant P-value for the genotype. 