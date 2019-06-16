# hogwash(): The only function you need to know

The hogwash function with default values included.  
  
```
hogwash(pheno, 
        geno,  
        tree,      
        file_name = paste(Sys.Date(), "_hogwash", sep = ""),
        dir = ".",
        perm = 10000,
        fdr = 0.15,
        bootstrap = 0.70,
        group_genotype_key = NULL)
```

`pheno` Phenotype   
`geno` Genotype  
`tree` Phylogenetic tree  
`file_name` Prefix for both the .pdf and .rda output files  
`dir` Directory in which to save the output files
`perm` Number of permutations to run  
`fdr` False discovery rate  
`bootstrap` Lowest value bootstrap value to consider a tree edge to be high confidence  
`group_genotype_key` Key to put genotypes into biologically meaningful groups  
  
See the next page for detailed descriptions of inputs.  
