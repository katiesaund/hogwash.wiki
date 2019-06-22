Bacterial GWAS are the application of the GWAS method, pioneered in humans since the mid-2000s, to bacterial genomes. Bacterial genomes present different pros and cons that human genomes when applying GWAS methods. Bacteria have clonal populations, so it's easy to identify false positives when associating genetic loci with phenotypes therefore it's critical to control for population structure during association testing.

Here are two great bGWAS reviews: 

* [2015: The advent of genome-wide associations studies for bacteria by Chen & Shapiro](https://www.ncbi.nlm.nih.gov/pubmed/25835153) 
* [2016: Microbial genome-wide association studies: lessons from human GWAS by Power, Parkhill, & de Oliveira](https://www.ncbi.nlm.nih.gov/pubmed/27840430)
  
And seminal bGWAS papers: 
* [2013: Genome-wide association study identifies vitamin B5 biosynthesis as a host specificity factor in Campylobacter by ](https://www.ncbi.nlm.nih.gov/pubmed/23818615) The first bGWAS I can find. 
* [2013: Genomic Analysis Identifies Targets of Convergent Positive Selection in Drug Resistant Mycobacterium tuberculosis by Farhat et al.](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC3887553/)  which introduced the PhyC method which uses convergence to identify loci associated with antibiotic resistance in Mycobacterium tuberculosis. 
* [2016: Genomic and functional analyses of Mycobacterium tuberculosis strains implicate ald in D-cycloserine resistance by Desjardins et al.](https://www.ncbi.nlm.nih.gov/pubmed/27064254) This paper has my favorite experimental validation of a putative bGWAS hit (see figure 4).
* [2018: A phylogenetic method to perform genome-wide association studies in microbes that accounts for population structure and recombination by Collins & Didelot](https://www.ncbi.nlm.nih.gov/pubmed/29401456) TreeWAS is a powerful, easy to use R package with three different methods for performing bGWAS. 

Next: the [hogwash algorithms](https://github.com/katiesaund/hogwash/wiki/B\)-hogwash-algorithms).