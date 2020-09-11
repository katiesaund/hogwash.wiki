Sometimes running hogwash can lead to an a large number of results. This page will provide some suggestions for dissecting these results. 

### Plot all of your variants: P-value vs. epsilon
Example code to plot your variants: 
```
library(tidyverse)
load("phyc_output_file_name.rda")
df <- as_tibble(cbind(hogwash_phyc$hit_pvals$fdr_corrected_pvals, 
                      hogwash_phyc$convergence$epsilon))
colnames(df) <- c("P-value", "Epsilon")
df %>% 
  ggplot(aes(x = Epsilon, y = `P-value`)) + 
  geom_jitter()
```
<img src="https://github.com/katiesaund/hogwash/blob/master/inst/wiki_images/good_correlation_p_e.png" width="500" >


### Use the raw P-value to adjust the P-value with your preferred method
If you would rather use Bonferroni to adjust your P-values you can access the raw, -log(P-values) in hogwash_phyc$raw_pvals and then apply Bonferroni yourself. 
```
p.adjust(hogwash_phyc$raw_pvals[, 1], method = "bonferroni")
```


### Highly significant variants with low convergence may be due to high beta<sub>genotype</sub>
We expect a positive correlation between the -log(P-value) and epsilon for the variants tested, as shown in this plot.  

<img src="https://github.com/katiesaund/hogwash/blob/master/inst/wiki_images/good_correlation_p_e.png" width="500" >

 Sometimes variants clearly buck this trend; some variants are highly significant but also have low epsilon values. Notice many of the genotypes highlighted in red. 

<img src="https://github.com/katiesaund/hogwash/blob/master/inst/wiki_images/poor_correlation_p_e.png" width="500" >

In our own data we find that some variants with relatively high beta<sub>genotype</sub> are highly significant but have very low epsilon values. The red genotypes from the previous plot are shown again here in red.  

<img src="https://github.com/katiesaund/hogwash/blob/master/inst/wiki_images/poor_correlation_beta_p.png" width="500" >

<img src="https://github.com/katiesaund/hogwash/blob/master/inst/wiki_images/poor_correlation_beta_e.png" width="500" >

We've observed that some of these variants are highly dispersed on the tree and as a result can have fairly low confidence ancestral reconstructions so their reconstruction is limited to a very shallow portion of the tree. In the following tree, which illustrates genotype transitions for one such genotype, notice that much of the tree is low confidence (grey edges). Sim25149 has a high beta<sub>genotype</sub> of 54. 


<img src="https://github.com/katiesaund/hogwash/blob/master/inst/wiki_images/sim25149_geno_trans.png" width="400" >

Contrast this to another genotype with far more high confidence tree edges; Sim162 has a low beta<sub>genotype</sub> = 5.

<img src="https://github.com/katiesaund/hogwash/blob/master/inst/wiki_images/sim162_geno_trans.png" width="400" >

Here are those two genotypes highlighted on the P-value vs. Epsilon plot. 

<img src="https://github.com/katiesaund/hogwash/blob/master/inst/wiki_images/poor_correlation_p_e_genotypes_of_interest.png" width="700" >

In effect, the restriction of the reconstruction to the tips of the tree and other very recent edges means that genotype transition edges may be found on only very short tree edges. As a result of these short edge length genotype transitions in addition to the presence some moderately long non-transition edges in the reconstruction the sampling method of the permutation step will result in a highly significant P-value for the genotype. 