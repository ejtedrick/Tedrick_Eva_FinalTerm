# Tedrick_Eva_FinalTerm
Final Project for Intro to Biocomputing Fall 2026

##Project Description
In this project, the TCGA Pan-Cancer gene expression dataset was used to 
explore differences in gene expression across five cancer types, and to 
investigate how feature filtering affects k-NN classification accuracy.

##Requirements
- R
- RStudio
- Pandoc
- ggplot2
- class
- caret
- patchwork
- rmarkdown
- knitr

##Data
- There are 801 samples and 20,531 gene expression features in this dataset.
- data.csv can be obtained from the TCGA-PANCAN-HiSeq-801x20531 dataset 
found in the final term assignment folder. Place the file at data/data.csv.
- label.csv is included in the repository in the data folder.
- data.csv is excluded from GitHub because it is larger than 
the file size limit.

##Analysis
To run the analysis:
- clone this repository
- place data.csv in the data folder
- open the project in RStudio
- open analysis.Rmd and click Knit

##Outputs
The expected outputs are:
- analysis.html
- results/cancer_sample_counts.csv
- results/high_expression_samples.csv
- results/expression_category_counts.csv
- results/knn_raw_vs_filtered_metrics.csv
- results/knn_raw_vs_filtered_confusion.csv
- results/sessionInfo.txt
- figures/top_two_variable_genes.pdf
- figures/pca_cancer_types.pdf
- figures/variable_gene_by_cancer.pdf
- figures/knn_pca_comparison.pdf

##Results
The raw k-NN model had a classification accuracy of 99.59% using 20,251 features,
and the filtered model had a classification accuracy of 99.17% using only 50 features.

This shows that a significant reduction of dimensionality was possible with 
relatively minimal loss of classification accuracy.






