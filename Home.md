Welcome to the Enterococcus_Repo wiki!

This project was compiled by Sandra Jablonska, Gracec Chilton, and Ken Sandoval as part of Dr. Wheeler's COMP 383/483 Computational Biology class.

All are part of the Bioinformatics Program at Loyola University Chicago.


**Overview:**


**Goals & Non-Goals:**

Goal: Develop a Python pipeline utilizing both NCBI and SearchSRA databases to check for phage presence while also assessing overall abundance based on anatomical site.

Sub-goal: By inputing phage sequences or accession numbers, the SRA 

Rather than automating comparisons across all samples indiscriminately, the pipeline will compare one designated sample against others within the directory. ANI values will be generated for each comparison, iterating through all samples in the directory. These ANI values will then be cross-referenced to establish a basic phylogenetic relationship based on sample similarity. This approach has potential implications for elucidating evolutionary connections between samples initially perceived as similar strains, offering valuable insights for virus cataloging endeavors.

Non-goal: This pipeline will look at two samples and compare. It will not automate comparisons between ALL samples in a provided directory (this would be too multidimensional and likely overkill for this project). Only two samples at a time provided by the user will be analyzed.