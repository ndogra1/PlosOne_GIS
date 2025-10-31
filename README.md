# Mapping Disparities in Diabetic Eye Exam Adherence – R Code

This repository contains the single R script used for data cleaning, statistical analysis, and GIS figure generation in the manuscript:

**Dogra N, Geiss MP, Gearinger T, Delmerico A, Ramchandran R.**  
*Mapping Disparities in Diabetic Eye Exam Adherence Using Geographic Information Systems.*  
(PLOS ONE, 2025 – in review)

---

## File
| File | Description |
|------|--------------|
| `PlosOne_GIS_Analysis.R` | Performs all analysis steps: imports data, merges shapefiles, runs OLS regression, and generates univariate and bivariate choropleth maps. |

---

## Requirements
- **R version:** 4.3.0 or later  
- **Packages:** `ggplot2`, `sf`, `biscale`, `cowplot`, `readxl`, `writexl`, `dplyr`  

Install required packages:
```r
install.packages(c("ggplot2","sf","biscale","cowplot","readxl","writexl","dplyr"))
