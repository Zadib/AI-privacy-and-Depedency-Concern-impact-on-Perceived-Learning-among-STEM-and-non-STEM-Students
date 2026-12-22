# AI Concerns and Perceived Learning among STEM and Non-STEM Students

**Authors:** Adib Zainab and Wang Boxiong

**Course:** PPOL 5200: Accelerated Statistics  

**Instructor:** Michael Bailey

## Research question
Are students' concerns about data privacy and dependency on AI associated with higher or lower perceived learning from AI? Does this association differ between STEM and non-STEM students?

## Key findings
- Concerns are positively, not negatively, associated with perceived learning in the baseline model.
- The association is significantly stronger among STEM students.
- The results are correlational, not causal.

## Data
Prasetiyo, W. H. (2025). *Dataset of AI adoption usage, expectation, attitudes, perceptions, and motivations for learning in higher education* (Version 1). Mendeley Data. https://doi.org/10.17632/b89t4x2c2y.1

The survey covers 535 students; 414 are used in the models. The data file is not included in this repository.

## Method
OLS regression in R, with five nested models and a concerns-by-STEM interaction.

## Files
- [Paper (PDF)](Privacy%20Concern%20and%20Perceived%20learning/PerceivedLearningandConcern.pdf)
- [Analysis source (R Markdown)](Privacy%20Concern%20and%20Perceived%20learning/FinalProject.Rmd)

## Reproduce
1. Download the dataset from the link above and place it in the folder with the `.Rmd` file. Check that the file name matches the one in the code.
2. Install the packages: `install.packages(c("readxl","car","stargazer","tidyverse","sandwich","lmtest","rmarkdown"))`
3. Open the `.Rmd` in RStudio and click **Knit** (requires XeLaTeX, for example through `tinytex`).
