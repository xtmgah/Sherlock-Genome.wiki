# Sherlock-Genome: A R Shiny App for Genomic Analysis and Visualization

Welcome to the Sherlock-Genome Wiki! Here you will find an in-depth documentation of the R Shiny app. The app modules and overall app structure can be found below. In addition, each module is described, along with example inputs and outputs.

## App Overview
Below is a visual of the different modules and functions available in Sherlock-Genome: 

<img src="https://github.com/xtmgah/Sherlock-Genome/blob/master/Documentation_screenshots/Sherlock-Genome_main_figure.png">

## App Module Overview
| Module Category  | Applicable Modules | Purpose of Module |
| ------------- | ------------- | ------------- |
| Sample-level data QC  | Study Overview  | Brief summary about the project selected |
|                     | Manifest Information | View or inspect sample and subject level data |
|                     | NGSpurity |Explore NGSpurity pipeline output to investigate purity, ploidy, and clonality of samples
| Summaries of major genomic alterations  | Mutations  | Explore gene mutations across transcripts |
| | SCNA | Explore SCNAs using clustering and qplots |
| | Structural Variants | Explore structural variants in a sample at specific locations in the genome |
| Reports of advanced genomic analyses | Mutational Signatures | Explore data related to mutational signatures|
| | Genomic Landscape | Explore the genomic landscape of samples in a given project | 
| | Clonal Evolution | Explore measures of mutation time in each sample | 
| Functions related to different types of integrative analyses | Survival Analysis | Conduct a survival analysis using genomic alteration data | | | Integrative Analysis | Multiple options for analyses that take an integrative approach |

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

<img src="https://github.com/xtmgah/Sherlock-Genome/blob/master/Documentation_screenshots/Data_req_tree.png" height="700" width="300">

## Load Data
**User instructions:** Below is the Load Data page. Steps in submitting a project to be uploaded into the app’s modules include selecting a project and the modules a user wishes to load. This depends on which modules are available for the selected project. 

Below is an example of loading data for a project included in the Sherlock-Genome app. If uploading a user’s project from outside of the app, it is not required to have data for every module.

<img src="https://github.com/xtmgah/Sherlock-Genome/blob/master/Documentation_screenshots/Load_Data_input.png">

## Study Overview

**Purpose:** This module is meant to provide an overview of a selected project. 

Below is the study overview example for the Sherlock-_lung_ project TCGA samples:

<img src="https://github.com/xtmgah/Sherlock-Genome/blob/master/Documentation_screenshots/Study_Overview_new.png">

## Manifest Information

**Purpose:** This module allows for users to view and inspect sample level and/or subject level data.

### View Sample Level/View Subject Level

**User instructions:** Select specific columns at the sample or subject level, in addition to setting filtering criteria.

<img src="https://github.com/xtmgah/Sherlock-Genome/blob/master/Documentation_screenshots/Manifest_View_Sample.png">

### Inspect Sample Level/Inspect Subject Level

**User instructions:**  Inspect the sample level and/or subject level data using the functions included in the [`inspectdf`](https://alastairrushworth.github.io/inspectdf/) R package. First, select a single column name, or All columns, to inspect. Then, select the type of inspection to run.

<img src="https://github.com/xtmgah/Sherlock-Genome/blob/master/Documentation_screenshots/Manifest_inspect_input.png">

Below is an example of a truncated sample level result from the input provided above for the Sherlock-_lung_ project TCGA samples:

<img src = "https://github.com/xtmgah/Sherlock-Genome/blob/master/Documentation_screenshots/Manifest_inspect_output.png" height="500" width="500">

## NGSpurity

**Purpose:** The NGSpurity module allows for viewing NGSpurity pipeline results in the form of data tables and figures, which are generated by the pipeline or generated within Sherlock-Genome for the purpose of inspecting the data visually. 

### View Data QC
**User instructions:** Select specific columns for samples run through the NGSpurity pipeline, in addition to setting filtering criteria.

<img src="https://github.com/xtmgah/Sherlock-Genome/blob/master/Documentation_screenshots/NGSPurity_input.png"> 

### Inspect Data
**User instructions:** Inspect the NGSPurity sample level data using the functions included in the [`inspectdf`](https://alastairrushworth.github.io/inspectdf/) R package. First, select a single column name, or All columns, to inspect. Then, select the type of inspection to run. This is the same inspect function as seen under [Manifest Information](https://github.com/xtmgah/Sherlock-Genome/wiki/Documentation-for-Sherlock%E2%80%90Genome#manifest-information), but with the NGSpurity results instead.

### View Figures
**User instructions:** View the many figures generated by NGSpurity. Below is an image of the three different inputs a user needs in order to display a given figure.

Below is an example figure for the inputs specified:

<img src="https://github.com/xtmgah/Sherlock-Genome/blob/master/Documentation_screenshots/NGSpurity_View_Figures.png">

<img src="https://github.com/xtmgah/Sherlock-Genome/blob/master/Documentation_screenshots/NGSpurity_View_Figures_output.png" height="500" width="500">

## Mutations

**Purpose:** This module enables a user to generate several different figures with respect to MAF, TMB mutation data, including a mutation summary, a TMB plot, and a lollipop plot. The plots generated are similar to that of the MAF summary, TCGACompare, and lollipop plot functions used in the [`maftools`](https://github.com/PoisonAlien/maftools) R package.

### Mutation Summary
**User instructions:** Generate a mutation summary of an entire sample population within a project or group/s within the project.

<img src="https://github.com/xtmgah/Sherlock-Genome/blob/master/Documentation_screenshots/Mutations_Mut_Summary_input.png">

Six plots are included in the output figure:

* **Variant Classification:** Total counts across all samples in selected group(s) for each variant classification defined in the project data.
* **Variant Type:** Counts for each variant type across all samples in selected group(s) for each variant classification defined in the project data.
* **SNV Class:** Total counts across all samples in selected group(s) for each of the six mutation classes.
* **Variants per Sample:** Counts of all variants per individual sample in the selected group(s). These are color coded to match the variant classification categories in the top left plot.
* **Variant Classification Summary:** Similar to the top left plot which showed counts per variant classification, this plot displays variant classification in a boxplot format, providing additional information as to where samples fall for each variant classification category.
* **Top 10 Mutated Genes:** Top 10 most mutated genes when considering the percentage of samples with at least one mutation in a given gene. The bars are color coded by variant classification, and a black coloration denotes that an individual had multiple mutation types for a given gene.

Below is an example of an output figure:

<img src="https://github.com/xtmgah/Sherlock-Genome/blob/master/Documentation_screenshots/Mutations_Mut_Summary_output.png">

### TMB Comparison
**User instructions:** Create a TMB comparison plot of the project selected and the TCGA cohorts. The inputs are optional, and include a Group selection and the name of the project cohort on the resulting plot.

<img src="https://github.com/xtmgah/Sherlock-Genome/blob/master/Documentation_screenshots/Mutations_TMB_input.png">

Below is an example plot output. Notice that the name of the Cohort on the plot is the default, ‘Cohort’, when a name is not provided.

<img src="https://github.com/xtmgah/Sherlock-Genome/blob/master/Documentation_screenshots/Mutations_TMB.png">

### Lollipop Plot
**User instructions:** Generate a lollipop plot for mutations in a specific gene within the data of the project selected.  The user will follow the following steps to create their lollipop plot. See the example inputs selected below.

<img src="https://github.com/xtmgah/Sherlock-Genome/blob/master/Documentation_screenshots/Mutations_Lollipop_input.png">

Below is an example of a lollipop plot and annotation table created for _TP53_:

<img src="https://github.com/xtmgah/Sherlock-Genome/blob/master/Documentation_screenshots/Mutations_Lollipop_plot_output.png">

<img src="https://github.com/xtmgah/Sherlock-Genome/blob/master/Documentation_screenshots/Mutations_Lollipop_table_output.png">

## SCNA

**Purpose:** The SCNA module allows for viewing the SCNA data for a given project, performing cluster analysis, and viewing GISTIC amplification and deletion plot outputs.

### Inspect Data
**User instructions:** Explore the SCNA data with the options to select specific columns or use filtering criteria.

<img src="https://github.com/xtmgah/Sherlock-Genome/blob/master/Documentation_screenshots/SCNA_ViewQC.png" >

### Clustering
**User instructions:** Perform clustering analysis based on the SCNA data for the selected project. The only input required is at least two samples in which to perform clustering on.

<img src="https://github.com/xtmgah/Sherlock-Genome/blob/master/Documentation_screenshots/SCNA_Clustering_Input.png">

Below is an example of the table output using a handful of TCGA samples, which includes the CNV cluster assignment for each input sample.

<img src="https://github.com/xtmgah/Sherlock-Genome/blob/master/Documentation_screenshots/SCNA_Clustering_table_output.png">

The plot output includes a heatmap of the clustering result, including the events on each chromosome per sample, as well as the overall frequency at each genomic position across samples.

**Note:** You will see a progress message as the clustering analysis is running. Sometimes the results take a few minutes to generate (depending on the number of samples input).

### GISTIC Output
**User instructions:** Select ‘Amplification’ or ‘Deletion’ to display the corresponding GISTIC output plot. Documentation for GISTIC, which identifies regions of amplification or deletion across samples, can be found [here](https://broadinstitute.github.io/gistic2/).

<img src="https://github.com/xtmgah/Sherlock-Genome/blob/master/Documentation_screenshots/SCNA_GISTIC_output.png">

Below is an example amplification plot output from GISTIC:

<img src="https://github.com/xtmgah/Sherlock-Genome/blob/master/Documentation_screenshots/SCNA_GISTIC_output2.png" height="700" width="500">

## SV

**Purpose:**  Use the SV module to run the ReConPlot (REarrangement and COpy Number Plot) function.

### ReConPlot
**User instructions:** Users select one tumor barcode and genomic coordinates to generate a ReConPlot (REarrangement and COpy Number Plot).

Below is an example plot generated using the following inputs:

<img src="https://github.com/xtmgah/Sherlock-Genome/blob/master/Documentation_screenshots/SV_input.png">

<img src="https://github.com/xtmgah/Sherlock-Genome/blob/master/Documentation_screenshots/SV_plot_output.png" height="500" width="1000">

## Mutational Signatures

**Purpose:** Visualize mutation clustering for a given sample, generated by the [SigProfilerClusters](https://github.com/AlexandrovLab/SigProfilerClusters) tool.

**User instructions:** Select a tumor barcode from the project selected to display mutation clustering for the given sample. Figures include distance between mutations, VAF, and density of mutations across chromosomes.

Below is an example input and figure:

<img src="https://github.com/xtmgah/Sherlock-Genome/blob/master/Documentation_screenshots/Mut_Sigs_input.png">

<img src="https://github.com/xtmgah/Sherlock-Genome/blob/master/Documentation_screenshots/Mut_Sigs_output.png" height="500" width="1000">

## Genomic Landscape

**Purpose:** Explore the genomic landscape of samples from the selected project. 

### View genomePlot
**User instructions:** Explore the genomic landscape of samples from the selected project. Users select a tumor barcode (i.e. sample) to display the plot.
The plots were generated using the [genomePlot() function from the Signature Tools Lib R package](https://github.com/Nik-Zainal-Group/signature.tools.lib/), which is used for mutational signature analysis. The plots display somatic variants across the genome, including single nucleotide variants (SNV), small insertions and deletions (indels), copy number variants (CNV), and rearrangements, using both a circos plot as well as bar plots to represent counts for the different types of mutations. 
An example output figure is shown below.

Additional information about the Signature Tools Lib package and its functions can be found on the [Signature Tools Lib GitHub page](https://github.com/Nik-Zainal-Group/signature.tools.lib). The paper, [A practical framework and online tool for mutational signature analyses show intertissue variation and driver dependencies](https://www.nature.com/articles/s43018-020-0027-5), also contains a lot of useful information regarding use of the package.

<img src="https://github.com/xtmgah/Sherlock-Genome/blob/master/Documentation_screenshots/Genomic_Landscape_output.png" height="500" width="700">

## Clonal Evolution

**Purpose:** Explore figures generated using the [MutationTimeR R package](https://github.com/gerstung-lab/MutationTimeR?tab=readme-ov-file), which capture aspects of clonal evolution such as mutation time, copy number, and VAF.

**User instructions:** Select a tumor barcode (i.e. sample) to display a figure that highlights different aspects of clonal evolution- mutation time, copy number, and VAF. 

Below is an example input and corresponding figure:

<img src="https://github.com/xtmgah/Sherlock-Genome/blob/master/Documentation_screenshots/Clonal_evolution_input.png">

<img src="https://github.com/xtmgah/Sherlock-Genome/blob/master/Documentation_screenshots/Clonal_Evolution_output.png" height="500" width="1000">

## Survival Analysis

**Purpose:** Users have the ability to conduct a survival analysis based on the reference level of their choosing for a given genomic alteration.

**User instructions:** Conduct a survival analysis using the genomic alteration data available for the selected project. There are a few inputs the user needs to select to run the analysis:

| Input  | Description | 
| ------------- | ------------- | 
| Genomic Alteration | Select single genomic alteration to run the analysis on. |
| Group | Select one group from the data to run the analysis on. Only one group can be selected |
|Reference Group | Used in the analysis as a control for the survival comparison. For example, a 'No' reference means that patients whose mutation status was 'No' will be used as the reference. A 'Yes' reference means that patients whose mutation status was 'Yes' will be used as a reference. |

Below is an example survival analysis input, table and plot output for the genomic alteration, Gender|Overall Feature, using Female as the reference level.

<img src="https://github.com/xtmgah/Sherlock-Genome/blob/master/Documentation_screenshots/Survival_input.png">

<img src="https://github.com/xtmgah/Sherlock-Genome/blob/master/Documentation_screenshots/Survival_output.png" height="500" width="500">

## Integrative Analysis

**Purpose:**  There are several functions included in this module, ranging from enrichment and association testing to oncoplot and wordcloud generation.

### Enrichment Analysis
**User instructions:** Select specific options in order to run a desired enrichment analysis. The output includes a result table and a volcano plot that helps to visualize which alterations are enriched. If a user selects a second genomic alteration, an additional plot, a bar plot, is generated using the two genomic alterations selected.

The following are explanations of the inputs for running the enrichment analysis:

| Input  | Description | 
| ------------- | ------------- | 
| Genomic Alteration I | This is input for an individual fisher test to be conducted for the genomic alteration selected against all of the other genomic alterations in the dataset. |
| Sample List | Select specific samples to be included in the analysis. This must be a text file with tumor barcodes in one column.|
| Group | This allows you to select at least one (can be more than one) specific population to be included when running the tests.|
| Genomic Alteration II | The second variable that will be used in generating the fisher bar plot.|
| Exclude Variable(s) | Select variables to remove from the enrichment analysis.|
| Exclude Source Categories | Select source categories (i.e. Mutation Driver, Epigenomic Driver) to be removed from the enrichment analysis.|
| Keep Variables | Select variables to be included in the enrichment analysis. |
| Keep Source Categories | Select source categories (i.e. Mutation Driver, Epigenomic Driver) to be kept in the enrichment analysis. |
| Minimum Frequency | The minimum frequency of enrichment for a given genomic alteration to be included in the Results table. The default value is 0.03. |
| Frequency Column Name | The specific frequency a user might be interested in. This can be an overall frequency, or specific to a population in the study. The default is Freq (includes all populations). |
|Type of test | The test can be a fisher test or a glm (generalized linear model). |
|FDR cutoff | The cutoff value for the False Discovery Rate (FDR). The default value is 0.1. This cutoff applies only to the volcano plot output. |

Below are example inputs:

<img src="https://github.com/xtmgah/Sherlock-Genome/blob/master/Documentation_screenshots/Enrichment_input.png">

Below are example outputs:

Results table:

<img src="https://github.com/xtmgah/Sherlock-Genome/blob/master/Documentation_screenshots/Enrichment_output.png">

Volcano plot:

<img src="https://github.com/xtmgah/Sherlock-Genome/blob/master/Documentation_screenshots/Enrichment_output2.png" width="700">

Barplot (when _Genomic Alteration II_ is selected):

<img src="https://github.com/xtmgah/Sherlock-Genome/blob/master/Documentation_screenshots/Enrichment_output3.png" width="700">

### Fisher Bar Plot
**User instructions:** This function allows for users to generate a bar plot based on the result of a fisher test between two genomic alterations.

There are only a few options users must consider in order to run the test and generate the plot:

| Input  | Description | 
| ------------- | ------------- | 
| Genomic Alteration I | The first variable that will be used in generating the fisher bar plot. |
| Genomic Alteration II | The second variable that will be used in generating the fisher bar plot.|
| Sample List | Select specific samples to be included in the analysis. This must be a text file with tumor barcodes in one column. |
| Group | This allows you to select at least one (can be more than one) specific population to be included when running the tests. |

Below is an example plot generated by the function:

<img src="https://github.com/xtmgah/Sherlock-Genome/blob/master/Documentation_screenshots/Fisher_output.png" width="700">

### Association Testing
**User Instructions:**  Run a bivariable association or a multivariable association test.  
There are several inputs for a user to select when setting up the association test after selecting the data they will use for testing.

_Select one or more datasets for association testing_
Data from the selected study that the user can choose from to conduct association tests. This includes data from throughout the entire application, including sample and subject level data, survival data, and NGSpurity data, depending on what input project is selected initially.

<img src="https://github.com/xtmgah/Sherlock-Genome/blob/master/Documentation_screenshots/Association_input_dataset.png">

**Bivariable Analysis**

The following table includes the inputs for bivariable analysis.

| Input  | Description | 
| ------------- | ------------- | 
| Variable One | The first variable to be used in the bivariable analysis. |
| Filter (>0) | Filter any values for the first variable selected that are not greater than 0.
| Log2 | Take the log2 of the first variable selected. |
| Collapse Level | Level of the first variable selected that you want to remain while all other levels of the variable are collapsed into ‘Other’. |
| Variable Two | The second variable to be used in the bivariable analysis. |
| Filter (>0) | Filter any values for the second variable selected that are not greater than 0.
| Log2 | Take the log2 of the second variable selected.
| Collapse Level| Level of the second variable selected that you want to remain while all other levels of the variable are collapsed into ‘Other’. Only an option for categorical variables.|
| Test type | The type of association test the user chooses to run. Options include parametric, nonparametric, robust, bayes, fisher, or skit. Type options change depending on the data type of the input variables (continuous vs categorical). Default type is parametric.|
| Group Variable | Group the data by one variable for the analysis.|

Below are example inputs and outputs for a bivariable analysis:

<img src="https://github.com/xtmgah/Sherlock-Genome/blob/master/Documentation_screenshots/Bivariable_input.png" height="600" width="400">

Plot Output:

<img src="https://github.com/xtmgah/Sherlock-Genome/blob/master/Documentation_screenshots/Bivariable_output.png" height="400" width="700">

**Multivariable Analysis**

The following table includes the inputs for multivariable analysis.

| Input  | Description | 
| ------------- | ------------- | 
| Regression Formula | Type of regression and regression model. Model type options include linear models (lm) or generalized linear model (glm).|
| Group Variable | Group the data by one variable for the analysis.|

Below are example inputs and outputs for a multivariable analysis:

<img src="https://github.com/xtmgah/Sherlock-Genome/blob/master/Documentation_screenshots/Multivariable_input.png" width="400">

<img src="https://github.com/xtmgah/Sherlock-Genome/blob/master/Documentation_screenshots/Multivariable_output.png" width="1000">

### Oncoplot
**User instructions:** Generate an oncoplot using the different genomic alterations and/or source categories in the project selected.

There are several different options users have in deciding what inputs to use when setting up the oncoplot:

| Input  | Description | 
| ------------- | ------------- | 
| By genomic alteration | Select from a list of genomic alterations for generating the oncoplot.|
| By genomic alteration text input | Enter the genomic alterations to be used in generating the oncoplot by text input.|
| By source category | Select one or more source categories to be used in generating the oncoplot (i.e. Overall Feature, Mutation Driver, Epigenomic Driver)|
| By source category feature frequency | Select one or more source categories to be used in generating the oncoplot (i.e. Overall Feature, Mutation Driver, Epigenomic Driver) based on feature frequency. |
| Order by Input- For inputs by genomic alteration only|Order the genomic alterations in the oncoplot by the order they were input. Otherwise, they will be ordered by the percentage of samples that have the data for the input variables.|

Below is an example of an oncoplot generated using individual genomic alterations as input:

<img src="https://github.com/xtmgah/Sherlock-Genome/blob/master/Documentation_screenshots/Oncoplot_input.png">

<img src="https://github.com/xtmgah/Sherlock-Genome/blob/master/Documentation_screenshots/Oncoplot_output.png">

### Genomic Features Wordcloud
**User instructions:** Select one tumor barcode from the dropdown list. This generates two separate word clouds, one based on only driver events, and the other based on any other events. Alterations are colored based on the legend found at the bottom of the wordclouds.

Below is an example wordcloud output plot using a TCGA sample as an example:

<img src="https://github.com/xtmgah/Sherlock-Genome/blob/master/Documentation_screenshots/Wordcloud_input.png">

<img src="https://github.com/xtmgah/Sherlock-Genome/blob/master/Documentation_screenshots/Wordcloud_output.png">

## Documentation

**Data Requirement Info**
Select modules, submodules, and file names to display examples and required columns for files when a user wishes to upload their own data into the app.

**Project Info**
Brief descriptions about each of the studies included in the app.

**Module Info**
Brief descriptions about each of the modules included in the app.

## Frequently Asked Questions

Answers frequently asked questions and answers regarding the app.

