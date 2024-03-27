# **Welcome to the Enterococcus_Repo wiki!**

This project was compiled by Sandra Jablonska, Grace Chilton, and Ken Sandoval as part of Dr. Wheeler's COMP 383/483 Computational Biology class.

All are part of the Bioinformatics Program at Loyola University Chicago.

## **References:**   
Phage Accession Numbers
 
CP124962 --> Enterococcus phage 1_EfsC1_EF62phi

MZ333458 --> Enterococcus phage SEsuP-1

**Texas Phage Paper:**

Sharon BM, Arute AP, Nguyen A, Tiwari S, Reddy Bonthu SS, Hulyalkar NV, Neugent ML, Palacios Araya D, Dillon NA, Zimmern PE, Palmer KL, De Nisco NJ. 2023. Genetic and functional enrichments associated with Enterococcus faecalis isolated from the urinary tract. mBio 14:e02515-23. https://doi.org/10.1128/mbio.02515-23


**Machine Learning Analysis of _E. faecalis_ strains:**


Hochstedler-Kramer, B.R., Ene, A., Putonti, C. et al. Comparative genomic analysis of clinical Enterococcus faecalis distinguishes strains isolated from the bladder. BMC Genomics 24, 752 (2023). https://doi.org/10.1186/s12864-023-09818-z

## **Overview:**

_Enterococcus faecalis_ is a common gastrointestinal tract (GI) bacteria. It is usually harmless in the GI but can cause severe infection when spread. This ability to be an opportunistic pathogen is noted as _E. faecalis_ is a predisposing factor for urinary tract infections (UTIs). There is a knowledge gap in how _E. faecalis_ colonizes and survives in the urinary tract. Urinary tract infections present a global health issue that is disproportionately affecting women, with more than 60% of women encountering at least one UTI in their lifetime. 

Identifying causes of UTI's have been difficult, explanations range from a high abundance of certain bacteria to specific predispositions for having them. While current bioinformatic approaches have classified _E. faecalis_ strains, assessed virulence, phylogeny and gene enrichment, there are still unknowns for the deeper understanding of the genetic mechanisms in place. Furthermore, machine learning advancements have been using publicly available genomes along with associated metadata to test if identification based off of genome can tell the isolation site it came from. Tools needed for such studies include repositories such as NCBI and SearchSRA.

SearchSRA is a bioinformatic tool that utilizes the input of nucleotide or protein sequences against a repository of metagenomes available. Akin to NCBI-BLAST, input sequences are searched against the whole SRA database along with isolation sources ranging from environmental to the human body. While NCBI-BLAST and SRA cannot work in tandem, SRA/SAA IDs are consistent between the two databases, which makes producing a pipeline between them functional. SearchSRA can help identify specific genes, metabolisms, and proteins conserved across different isolation sources.  

## **Context:**

A study from Texas performed a comparative genomic analysis study from 33 closed genome assemblies and four highly contiguous assemblies to identify gene enrichment in urinary strains of _E. faecalis_ compared to strains from the GI and blood. This study found high phylogenetic diversity between urinary strains and relatedness between GI and urine isolates. Furthermore, three distinct phages were found through the plasmid finder, which we used for our project. These phages were distinctly conserved in GI and Urine strains, leading to whether these prophages are integrated specifically into _E. faecalis_ strains? If so, can they be distinctly identified as urinary or GI tract isolation sites compared to others?

Inspired by this paper, utilizing machine learning approaches, Dr. Putonti and the Wolfe lab compared 111 _E. faecalis_ genomes isolated from bladder, urogenital, blood, and fecal samples. They found plasmid-associated genes enriched and rare in the bladder genomes compared to the remaining samples. Using the previous data as the training set for the machine learning model, 682 publicly available _E. faecalis_ strains were tested to classify strains as either bladder or non-bladder strains with high accuracy. Results showed that transposable elements and phages have the potential to be used for differentiation.

In the culmination of all previous observations, the goal of this project is to have a more extensive sampling size and provide insight into the overall abundance of where these specific _E. faecalis_ phages are found anatomically. Having been previously observed prevalently in urine samples, will that be the case?  

## **Goals & Non-Goals:**

**Goal:** Develop a Python pipeline utilizing both NCBI and SearchSRA databases to check for phage presence. "Top hits" or results from SearchSRA will have SRA/SAA ids associated. From these ids, cross reference to NCBI to attain isolation sites and conduct overall abundance statistics to see if specified prophages are mostly found in _E. faecalis_ strains isolated from urine.  

**Sub-goal:** Rule out false positives from SearchSRA with predetermined criteria. SearchSRA has the issue of producing hits even if only one read is observed from the intended output. Criteria will be decided to limit these false positives either through query coverage of another percent measure of the wanted prophage.

**Non-goal:** This pipeline will look at _E. faecalis_ species only. If there is time to automate SearchSRA to be able to look at all bacterial strains, we will do so. No further involved statistics will be done other than overall abundance. 

The user would benefit from this project by being able to run phage accession ids to cross check the whole SearchSRA database. Followed with the ability to cross-check with the NCBI database, the user will have a log of top hits seen from each phage, an isolation site for each hit and overall abundance of location presence. 

We will measure success by being able to run the program and receive statistics and a log of top hits as output. 

## **Proposed Solution:**
Links to the tools used: 
blast+
* https://blast.ncbi.nlm.nih.gov/doc/blast-help/downloadblastdata.html#blast-executables
 
SearchSRA 
* https://www.searchsra.org/ 

SearchSRA
* ToolKit https://github.com/linsalrob/SearchSRAToolKit

Our proposed solution involves constructing a pipeline designed to analyze a user-inputed prophage accession number against samples in the SearchSRA database. Through this, a generated list of top hits, or results that have the presence of accession sample inputed will be produced. 

Following a criteria step will be done in python with the previously generated list to search through query coverage or percent similarity to sequences inputed and filter out hits that do not meet the criteria. 

Having generated a "filtered" list in which accession number and all results are kept, the pipeline will work to then move to NCBI and crosscheck all SRA ids with NCBI's before appending the isolation site to the "filtered" list. 

Light statistics will follow with each prophage having a subsection where overall abundance is calculated from all the isolation sites present from respective hits. 

We will also attempt to statistically test if the phage is more likely to be found in the bladder as opposed to other locations. One test we will utilize is the T-test to run a test on a null-hypothesis on whether these phages are exclusive to the bladder with an alternative hypothesis in which the phages are not exclusive to the bladder. Another statistical test we will run is the chi-squared test. We will be utilizing Rstudio and SAS On Demand to perform the biostatistics. 

To visualize the searchSRA filtered results, bar plots of the number of hits vs. the tissue type will be generated. These bar plots will be generated for each phage.
 
For a user-friendly approach, there will be a CSV file written out with top 10 hits from each prophage input with overall abundance being done on all hits generated. Our solutions hopes to have be a fast alternative to the user in crosschecking presence of prophages across a while range of isolation sources. 

We will test the code with a three specific Enterococcus observed prophages. The pipeline is broken down into four steps: SearchSRA search, SearchSRA false positive mitigation, finding of isolation sources for each kept accession, with overall abundance statistics and chi square analysis. 

<img width="382" alt="Screenshot 2024-03-15 at 10 41 18 AM" src="https://github.com/smjablonska/Enterococcus_Repo/assets/103958073/93ef9c1f-1934-45e6-8730-17016bac2094">



## **Milestones:**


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










