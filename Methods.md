An overview of different Mendelian randomization methods for evaluating the causal effect of an exposure on an outcome.

## Standardizing and harmonizing GWAS SumStats
Two-sample MR methods require the use of summary statistics from genome-wide association studies, including single nucleotide polymorphisms (SNPs), beta coefficients, standard errors, p-values, and allele frequencies. However, the historical lack of standards for data content and file formats in GWAS summary statistics has resulted in heterogeneous data sets. To address this issue, standardizing and harmonizing the GWAS summary statistics is crucial before conducting MR analyses. The [GWAS Catalog](https://www.ebi.ac.uk/gwas/home) and [OpenGWAS](https://gwas.mrcieu.ac.uk/) platforms have developed formats such as GWAS-SSF (Hayhurst et al. 2022) and GWAS-VCF (Lyon et al. 2021) to facilitate sharing of GWAS SumStats. Tools like [MungeSumstats](https://neurogenomics.github.io/MungeSumstats/index.html) (Murphy et al 2021) and GWAS2VCF (Lyon et al. 2021) are available that provide rapid standardization and quality control of GWAS SumStats.

## Core MR methods 
IVW: 

MR-Egger: 

Weighted Mode: 

Weighted Median: 


![alt text][mr_res]


The relationship between SNP effects on the exposure and SNP effects on the outcome can be visualized through a scatter plot. The slopes of the lines correspond to the estimated causal effect for each method. 

![alt text][mr_scatter]


Forest plots can be used to display the Wald ratio for single SNPs and their combined effects. 

![alt text][mr_forrest]


Sensetivity analyses are used to evaluate if the causal estimates are robust to violations of MR underlying assumptions. 

## References 

- Hayhurst, J. et al. A community driven GWAS summary statistics standard. Biorxiv 2022.07.15.500230 (2022) doi:10.1101/2022.07.15.500230.
- Lyon, M. S. et al. The variant call format provides efficient and robust storage of GWAS summary statistics. Genome Biol 22, 32 (2021).
- Murphy, A. E., Schilder, B. M. & Skene, N. G. MungeSumstats: A Bioconductor package for the standardisation and quality control of many GWAS summary statistics. Bioinformatics 37, btab665- (2021).
  
  
[mr_res]: https://github.com/AndrewsLabUCSF/MR-tutorial/blob/main/results/tables/mr_res.png "MR Results Table"  

[mr_scatter]: https://github.com/AndrewsLabUCSF/MR-tutorial/blob/main/results/plots/mr_scatter.png "MR Scatterplot"  

[mr_forest]: https://github.com/AndrewsLabUCSF/MR-tutorial/blob/main/results/plots/mr_forrest.png "MR Forrest Plot"  