An overview of different Mendelian randomization methods for evaluating the causal effect of an exposure on an outcome.

## Standardizing and harmonizing GWAS SumStats
Two-sample MR methods require the use of summary statistics from genome-wide association studies, including single nucleotide polymorphisms (SNPs), beta coefficients, standard errors, p-values, and allele frequencies. However, the historical lack of standards for data content and file formats in GWAS summary statistics has resulted in heterogeneous data sets. To address this issue, standardizing and harmonizing the GWAS summary statistics is crucial before conducting MR analyses. The [GWAS Catalog](https://www.ebi.ac.uk/gwas/home) and [OpenGWAS](https://gwas.mrcieu.ac.uk/) platforms have developed formats such as GWAS-SSF (Hayhurst et al. 2022) and GWAS-VCF (Lyon et al. 2021) to facilitate sharing of GWAS SumStats. Tools like [MungeSumstats](https://neurogenomics.github.io/MungeSumstats/index.html) (Murphy et al 2021) and GWAS2VCF (Lyon et al. 2021) are available that provide rapid standardization and quality control of GWAS SumStats.

## Core MR methods 
IVW: 

MR-Egger: 

Mode Based Estimators: 

Median Based Estimators: 


**Results:** In the fixed effects IVW analysis, higher geneticly predicted total cholesteroal levels are associated with increased risk of Alzheimer's disease. However, the majority of our pleiotropy robust methods are non-significant, suggesting that the causal effects may be biased.   

![alt text][mr_res]


The relationship between SNP effects on the exposure and SNP effects on the outcome can be visualized through a scatter plot. The slopes of the lines correspond to the estimated causal effect for each method. 

![alt text][mr_scatter]


Forest plots can be used to display the Wald ratio for single SNPs and their combined effects. 

![alt text][mr_forest]


Sensetivity analyses are used to evaluate if the causal estimates are robust to violations of MR underlying assumptions. The intercept term in MR-Egger regression can provide an indication of the presence of directional horizontal pleiotropy, and help to determine the robustness of the MR results. Directional horizontal pleiotropy refers to the situation where a genetic variant used as an instrumental variable in a Mendelian randomization (MR) study influences the exposure and outcome in the same direction. This can result in biased estimates of the causal effect of the exposure on the outcome, and compromise the validity of the MR results.

We observe that the MR-Egger regression intercept for Total cholesterol onto AD is significant, suggesting that the IVW causal estimate is biased by directional horizontal pleiotropy. 

![alt text][mr_plt]

Heterogeneity refers to the variability or diversity in the relationship between an exposure variable and an outcome variable across different genetic variants that are used as instrumental variables. Heterogeneity can arise due to several factors, including differences in the strength of the genetic associations with the exposure and outcome, differences in the direction of effect, or differences in the way that the genetic variants interact with other variables that may confound the relationship. Heterogeneity can pose a challenge for the validity of the MR results, as it may indicate that the assumption of a consistent relationship between the exposure and outcome across different SNPs is not met. If heterogeneity is present, it can indicate that the underlying causal relationship between the exposure and outcome is complex and cannot be captured by a single SNP or set of SNPs.

We can estimate heterogeneity using Cochran's Q Test. We observe that there is significant heterogeneity in the IVW and MR-Egger analysis, further highlighting  that the IVW causal estimates are likely biased. 

![alt text][mr_het]

## References 

- Hayhurst, J. et al. A community driven GWAS summary statistics standard. Biorxiv 2022.07.15.500230 (2022) doi:10.1101/2022.07.15.500230.
- Lyon, M. S. et al. The variant call format provides efficient and robust storage of GWAS summary statistics. Genome Biol 22, 32 (2021).
- Murphy, A. E., Schilder, B. M. & Skene, N. G. MungeSumstats: A Bioconductor package for the standardisation and quality control of many GWAS summary statistics. Bioinformatics 37, btab665- (2021).
  
  
[mr_res]: https://github.com/AndrewsLabUCSF/MR-tutorial/blob/main/results/tables/mr_res.png "MR Results Table"  

[mr_scatter]: https://github.com/AndrewsLabUCSF/MR-tutorial/blob/main/results/plots/mr_scatter.png "MR Scatterplot"  

[mr_forest]: https://github.com/AndrewsLabUCSF/MR-tutorial/blob/main/results/plots/mr_forrest.png "MR Forrest Plot"  

[mr_plt]: https://github.com/AndrewsLabUCSF/MR-tutorial/blob/main/results/tables/mr_plt.png "MR Pleiotropy Results Table"  

[mr_het]: https://github.com/AndrewsLabUCSF/MR-tutorial/blob/main/results/tables/mr_het.png "MR Heterogenity Results Table"  