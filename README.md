# Statistics in Bioinformatics

This lab uses R and Quarto to explore two datasets: soil measurements from Sweden and fungal operational taxonomic unit (OTU) read counts from poplar samples. The lab was completed as part of the module of *Statistics in Bioinformatics* as part of the course of [Bioinformatics BK0004 HT2026, 15 ECT credits](https://www.slu.se/en/student-web/studies/courses-and-programmes/course-search/kurser/b/bioinformatics/), at SLU (Swedish University of Agricultural Sciences), Uppsala, Sweden, autumn 2026.

- **Soil pH:** Used PCA and NMDS to explore patterns among samples, then compared linear models for predicting pH from latitude and nitrate deposition using leave-one-out cross-validation.
- **Fungal communities:** Filtered low-variation OTUs, visualized correlations and treatment groups, and used quasi-Poisson and negative binomial models to examine how read counts varied with treatment and location while accounting for sequencing depth.

## Reproduce the analysis

Open the lab’s `.qmd` file in RStudio and click **Render** to generate the report with the R code, figures, and interpretations.

## Tools and package

- R and RStudio
- Quarto

R package dependencies are managed with renv.

## Acknowledgments

The data and exercises were provided by:

*Teacher*: **Reza Arabi Belaghi**, PhD\
Researcher at the Department of Energy and Technology\
Swedish University of Agricultural Sciences

## Author

**Dakouri Kobri**\
Data Science, AI/ML, Bioinformatics, Pharmacology, Toxicology\
& Health Science Enthusiast\
[LinkedIn](https://www.linkedin.com/in/dakouri-m-kobri-009192208/)
