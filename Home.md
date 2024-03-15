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

Goal: Develop a Python pipeline utilizing both NCBI and SearchSRA databases to check for phage presence while also assessing overall abundance based on anatomical site.

Sub-goal: By inputing phage sequences or accession numbers, the SRA 

Rather than automating comparisons across all samples indiscriminately, the pipeline will compare one designated sample against others within the directory. ANI values will be generated for each comparison, iterating through all samples in the directory. These ANI values will then be cross-referenced to establish a basic phylogenetic relationship based on sample similarity. This approach has potential implications for elucidating evolutionary connections between samples initially perceived as similar strains, offering valuable insights for virus cataloging endeavors.

Non-goal: This pipeline will look at two samples and compare. It will not automate comparisons between ALL samples in a provided directory (this would be too multidimensional and likely overkill for this project). Only two samples at a time provided by the user will be analyzed.

Goals & Non-Goals (1 pt)

Goals should:

describe how the user will benefit from your project 
specify how you will measure success
Non-Goals are equally important to describe which problems you won’t be fixing so everyone is on the same page.

##Proposed Solution (2 pts)

Walk through a user experience to formalize your solution. Feel free to include many sub-sections and diagrams. Diagrams can include hand-drawn pics you take a photo of with your phone. This doesn’t have to be fancy. [Flowchart symbols](https://en.wikipedia.org/wiki/Flowchart) may be useful, but not required. Provide a big picture first, then fill in lots of details. Aim for a world where you can write this, then take a vacation off the grid, and another member of the team can just read it and implement the solution as you described.This section will vary based upon the type of solution you are developing. For instance, database development would include lists of tables and data stored. A web interface would focus on the page(s) to be developed and walk-through a ‘typical’ user (use case). For analysis pipelines, walk through the steps of the analysis; existing tools used must be listed with their dependencies and careful attention must be paid to inputs/outputs of existing tools. Tasks should be ranked in order of their importance. This will help you set your milestones and determine what tasks should be tackled first.

##Milestones (2 pts)

A list of measurable checkpoints. This is essential to determine if you are on-track to complete the project or if you are falling behind. My recommendation: determine your milestones after you have written the rest of your design doc. Weekly milestones are recommended as they will keep your team on task. Your team’s milestones will also be highlighted in your initial group presentation.

I suggest you build a table with weeks as rows and group members as columns. In each cell, note what each person will plan to accomplish that week. The level of granularity for these tasks is up to you; this may be one ‘evolving’ section of the document as specifics of the functionality becomes clearer. Divide tasks as equally as possible according to each individual’s strengths. Decide whether you’d like to pair program or work on sections individually. Everyone should test code. Those not doing the bulk of programming should do more of the writing for the Application Note and documentation. Presentation responsibilities should be divided up over the semester so everyone presents at some point.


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










