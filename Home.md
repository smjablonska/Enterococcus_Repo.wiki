Welcome to the Enterococcus_Repo wiki!

This project was compiled by Sandra Jablonska, Grace Chilton, and Ken Sandoval as part of Dr. Wheeler's COMP 383/483 Computational Biology class.

All are part of the Bioinformatics Program at Loyola University Chicago.

What should be in a design document?

##Overview (2 pts)

A high-level summary that your classmates, and more importantly, your client (faculty member), should understand. It should be no more than 3 paragraphs.

UTI causer - pathogenic bacteria with transient elements 
Phage has been seen as a indicator of anatomical site placement 
Will allow to distinguish if bacterial strain came from urine? 

##Context (1 pt)

A description of the problem at hand, why this project is necessary and what people need to know to assess this project.

**Goals & Non-Goals:**

Goal: Develop a Python pipeline utilizing both NCBI and SearchSRA databases to check for phage presence. "Top hits" or results from SearchSRA will have SRA/SAA ids associated. From these ids, cross reference to NCBI to attain isolation sites and conduct overall abundance statistics to see if specified prophages are mostly found in _ E. faecalis_ strains isolated from urine.  

Sub-goal: Rule out false positives from SearchSRA with predetermined criteria. 

Rather than automating comparisons across all samples indiscriminately, the pipeline will compare one designated sample against others within the directory. ANI values will be generated for each comparison, iterating through all samples in the directory. These ANI values will then be cross-referenced to establish a basic phylogenetic relationship based on sample similarity. This approach has potential implications for elucidating evolutionary connections between samples initially perceived as similar strains, offering valuable insights for virus cataloging endeavors.

Non-goal: This pipeline will look at E. faecalis species only. If there is time to automate SearchSRA to be able to look at all bacterial strains, we will do so. No further involved statistics will be done other than overall abundance. 

describe how the user will benefit from your project 
specify how you will measure success

**_Proposed Solution_**


<img width="382" alt="Screenshot 2024-03-15 at 10 41 18 AM" src="https://github.com/smjablonska/Enterococcus_Repo/assets/103958073/93ef9c1f-1934-45e6-8730-17016bac2094">



**Milestones**


| Dates |Things to get done |Sandra| Grace| Ken |
| ------------- | ------------- | ------------- | ------------- | ------------- | 
| March 3rd  | Spring break  | Spring break  | Spring break  | Spring break  |
| March 11th  | Class Presentation and Design Doc | Work on Design doc/Presentation  | Work on  Presentation  | Work on Presentation|
| March 18th  | Class Presentation   | Practice Presentation | Practice Presentation  | Practice Presentation  |
| March 25th  | Github repo check #1 (27th)  | Start working on SearchSRA + get credentials | SearchSRA false positive criteria code  | Upload sample data + work on metadata code |
| April 1st  | 5 minute group presentation  | Blend python code + work out kinks | Blend python code + work out kinks | Blend code if possible |
| April 8th  | Githup repo check #2  | Work on automating pipeline and comment code  | Work on automating pipeline and comment code | Work on automating pipeline and comment code  |
| April 15th  | Rough Draft Due  | Work on rough draft and finalize code  | Work on rough draft and finalize code  | Work on rough draft and finalize code  |
| April 22nd  | Final Presentation  | Practice Presentation | Practice Presentation  | Practice Presentation  |










