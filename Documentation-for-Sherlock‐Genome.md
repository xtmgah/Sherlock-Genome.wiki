Welcome to the Sherlock-Genome wiki!

# Sherlock-Genome: A R Shiny App for Genomic Analysis and Visualization

## App Structure
1. Load Data
2. Study Overview
3. Manifest Information
    - Sample Data
        - View Sample Data
        - Inspect Sample Data
    - Subject Data
        - View Subject Data
        - Inspect Subject Data
4.  NGSpurity
    - View Data QC
    - Inspect Data
    - View Figures
5. Mutations
    - Mutation Summary
    - TMB Comparison
    - Lollipop Plot
6. SCNA
    - Inspect Data
    - Clustering
    - GISTIC Output
7. SV
    - ReConPlot
8. Mutational Signatures
9. Genomic Landscape
    - View genomePlot
10. Clonal Evolution
11. Survival Analysis
12. Integrative Analysis
    - Enrichment Analysis
    - Fisher Bar Plot
    - Association Testing
    - Oncoplot
    - Genomic Features Wordcloud
13. Documentation
    - Data Requirement Info
    - Projet Info
    - Module Info

## Data Requirements

Data requirements Sherlock-Genome can be found  under the Documentation module and Data Requirement Info tab in the app. Here you will find example files and required column names for the different input files for each module. In addition, users can also refer to the [Data Requirements Excel spreadsheet](https://docs.google.com/spreadsheets/d/1XjoYzG1mQQiw0Dqm4shtXPPnJDAmLY4GPHsi1xuazKg/edit?usp=sharing) for additional detailed information regarding each file required for each module.

**Note One:** To upload data from a user project, organization of the files must follow the directory tree structure provided here. However, a directory for a given module CANNOT be created if there is no data for that module- if it is created and is empty, the app will not work.

**Note Two:** Three modules, Clonal Evolution, Genomic Landscape, and Mutational Signatures, all have an additional folder within them for file organization- MutationTime, genomePlot, and ClusteredMutations, respectively. 

User data structure and file organization for upload:
--MAKE TREE AN IMAGE AND PLACE HERE--

## Load Data

**User instructions:** Below is the Load Data page. Steps in submitting a project to be uploaded into the app’s modules include selecting a project and the modules a user wishes to load. This depends on which modules are available for the selected project. 

Below is an example of loading data for a project included in the Sherlock-Genome app. If uploading a user’s project from outside of the app, it is not required to have data for every module.

## Study Overview

After selecting a project, an overview of the study the user selected is loaded (if the user selected the study overview tab to be loaded). Below is the study overview example for the Sherlock-lung project TCGA samples:

## Manifest Information

**Purpose:** This module allows for users to view and inspect sample level and/or subject level data.

### Sample Level/Subject Level

_View Sample Level/View Subject Level_

**User instructions:** Select specific columns at the sample or subject level, in addition to setting filtering criteria.




