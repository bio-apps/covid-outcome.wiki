# Table of content

- [Overview](#overview)
- [Installation](#installation)
  * [Install with conda](#install-with-conda)
- [Requirements](#requirements)
- [Pipeline](#pipeline)
    + [Input file](#input-file)
    + [Output](#output)
    + [Configuration file](#configuration-file)
    + [Age](#age)
- [Outputs](#outputs)
  * [ML Table](#ml-table)
  * [Sequence Table](#sequence-table)
  * [Mutation Table](#mutation-table)
- [Citation](#citation)




# Overview
[CovidOutcome2](https://covidoutcome.bio-ml.com) is a SARS-CoV-2 mutation identification pipeline and a corresponding machine learning tool that is capable of predicting the outcome of the disease using the genome information and the age of a given patient.

# Installation
CovidOutcome2 is available as a standalone version and as a web application as well. Currently we provide the CovidOutcome2 via the conda package manager and as a simple python program. 

## Install with conda
Clone the repository and install the dependencies using the conda package manager.

```
git clone https://github.com/bio-apps/covid-outcome.git
cd covid-outcome
conda env create -f environment_cov_env.yml
conda activate cov_env
```
Basic usage:
```
usage: covidoutcome.py input output
 ```
``` input ``` = the covid sequences in fasta format

``` output ``` = the output directory
 
 For a detailed description of the outputs, please see the [documentation](https://github.com/bio-apps/covid-outcome/wiki/Documentation). 
 
 
 Using the provided example data and configuration:
 ```
 covid-outcome/bin/covidoutcome.py --config covid-outcome/data/PipelineConfig.yml \
  covid-server-app/data/test_data/samples_for_prediction_viz.fasta ./outcome
```

# Requirements
The CovidOutcome2 uses 3 external softwares: snpEFF, MAFFT and MUMmer. These softwares should be available in ```PATH```. Currently it is provided by bio-conda. If you use the package directly, not via conda or docker, then install these softwares separately and add to ```PATH``` and modify the configuration file if needed.
The memory and cpu requirements heavily depend on the input size. If you need prediction or mutation calling for large set of sequences (N>50000) we recommend to create multiple batch with size of 1000 or 10000 depending on the available resources. 


# Pipeline

The CovidOutcome2 pipeline performs the following steps:
  * Quality control: Check and validate the input sequence data
  * Multiple alignment: Performs multiple alignment with provided covid sequences
  * Mutation calling and annotation: identify the mutations in the sequences
  * Prediction of severity: based on the mutation profiles it predicts the expected outcomes.

The input is the covid sequences and the outputs are the following:
  * high quality sequences (in fasta)
  * identified and annotated mutations in VCF format
  * predicted outcomes for each sequences (tsv)

Generally, the configuration options such as the number of cpu cores used for the analysis are stored in the configuration file. 
The input arguments for the standalone version are the following:

**Arguments:**


**positional arguments:**
* `input:` SARS-CoV2 sequences in fasta format.
* `output:` output folders

***optional arguments***
* `config_file:` Path to the configuration file.
* `age:` File containing the age information for the provided sequences. Accepted file types: txt, tsv, csv, xlsx, xls.   

### Input file
The input should be in concatenated fasta format. 

### Output
The output files are stored in the user defined folder. For each run and calculation a virtually unique id is assigned (uuid4). This unique id is the prefix of the output files. The sequences also get a new id, which is guaranteed to be unique and can be used as primary keys in subsequent analysis.  

### Configuration file
Configurations are in data/Config.yml. The following values should be changed based on where are the needed programs on the system:
* InputQC / CongruenceQC / MummerPath
* MulipleAlignment / MAFFTPath
* MutationCalling / snp_eff_command
* MachineLearning / jadbio_executor

### Age
Inclulidng the patient age into the ML analysis significantly increases the prediction accuracy and performance. The age information should be provided as a separate file, in which each line contains a valid number in the same order as the sequences follow each other in the input sequence file. The accepted formats are: csv, tsv, txt, xls, xlsx. The recommended encoding for the txt files is UTF8. 


The default prerequisites:

* Maximum number of sequences in the file: 10000
* Minimum number of sequences in the file: 1
* The length of the sequences: 25000-35000 bases
* The expected GC content 
* The congruence score of the alignment to the reference genome is higher than 0.75.

If the IDs of the records in the fasta file are not unique, unique IDs are generated for each sequence.

The congruence score is calculated based on a Mummer alignment of the sequences to the reference genome. The congruence score is calculated as 1 - (D + F) / l, where D is the number of different nucleotides from the reference, F is how many more bases the sequence has than the reference and l is the length of the reference.


# Outputs

CovidOutcome2 outputs the results in table format. The column descriptions of the result tables are shown below.

## ML Table

The output ML Table contains information about the prediction for each sample. The model's features are selected from the annotated mutations and the model is evaluated on the samples, resulting in a prediction for the disease output. 

* **User ID:** Sequence ID given by the user input.
* **Age:** Age information if it is given by the user.
* **Mild Prediction Score:** Probability of whether the outcome is mild.
* **Prediction Score:** Probability of whether the outcome is severe.
* **Applied Model Type:** Type of model used for prediction. 
  * deep_model_with_age: Deep Learning model, including age.
  * deep_model_without_age Deep Learning model, excluding age.
  * automl_model_with_age: Automated machine learning provided by JADBio, including age.
  * automl_model_without_age: Automated machine learning provided by JADBio, excluding age.
* **Prediction Confidence:** Confidence of the prediction.
  * 0-0.2 and 0.8-1 high confidence
  * 0.2-0.4 and 0.6-0.8 low confidence
  * 0.4-0.6 undefined
* **Label:** Predicted label for the sample.
  * 0-0.5 Mild
  * 0.5-1 Severe

## Sequence Table

The output Sequence Table contains information about the quality control of the input sequences.
It runs MAFFT to align the sequences in the fasta file with the reference sequence (hCoV-19/Wuhan/WIV04/2019). Based on the alignment, SNV-s and indels are called for each sample, then subsequent mutations are grouped together. Large insertions and deletions at the beginning and at the end of the genome are filtered out, and an aggregated mutation table is generated.

The aggregated mutation table is converted to VCF format, and it is annotated with SNPEff based on the reference genome (NC_045512.2). The annotations are converted to standard mutation form:


* **User ID:** Sequence ID given by the user input.
* **Sequence Length:** Length of the sequence.
* **Sequence Header:** Fasta header of the sequence.
* **Sequence ID:** Unique sequence ID given by CovidOutcome2 pipeline.
* **Ids:** OK, if Sequence ID is given.
* **Uppercase:** OK, if the sequence is changed to uppercase characters.
* **Sequence Length:** OK, if the sequence length is appropriate (default: 0-35000).
* **ACTG Proportion:** OK, if the ratio ACTG characters in the sequence is high enough (default: 0.95).
* **GC Content:** OK, if the GC content of the sequence is appropriate (default: 0-100).
* **Congruence:** OK, if the congruence score of the sequence is high enough (default: 0.75). 
* **Summary:** OK, if all checks are OK.

## Mutation Table

The output Mutation Table contains information about the annotated mutations that were found in the input sequences.

* in case of coding regions: {protein name}_{mutation in HGVS format}
* in case of UTR regions: {protein name before}-{protein name after}_n.{mutation in HGVS format}

* **#CDS Position / Length:** Position and number of coding bases (one base includes START and STOP codons).
* **Distance to feature:** All items in this field are options, so the field could be empty.
* **Up/Downstream:** Distance to first / last codon
* **Intergenic:** Distance to closest gene
  * Distance to closest Intron boundary in exon (+/- up/downstream). If same, use positive number.
  * Distance to closest exon boundary in Intron (+/- up/downstream)
  * Distance to first base in MOTIF
  * Distance to first base in miRNA
  * Distance to exon-intron boundary in splice_site or splice _region
  * ChipSeq peak: Distance to summit (or peak center)
  * Histone mark / Histone state: Distance to summit (or peak center)
* **Effect:** Effect of this variant.
* **Gene Name:** Common gene name (HGNC). Optional: use closest gene when the variant is "intergenic".
* **HGVS.p:** If variant is coding, this field describes the variant using HGVS notation (Protein level).
* **ID:** Variant's ID.
* **Protein Position / Length:** Position and number of AA (one based, including START, but not STOP).
* **Putative impact:** A simple estimation of putative impact / deleteriousness : {HIGH, MODERATE, LOW, MODIFIER}.
* **Transcript biotype:** The bare minimum is at least a description on whether the transcript is {"Coding", "Noncoding"}. Whenever possible, use ENSEMBL biotypes.
* **Variation Type:** A single or multiple nucleotide is affected.
* **Mutation Length:** Length of the mutation.
* **cDNA Position / Length:** Position in cDNA and trancript's cDNA length (one based).
* **Mutation name:** Mutation name in standard form.
  * in case of coding regions: {protein name}_{mutation in HGVS format}
  * in case of UTR regions: {protein name before}-{protein name after}_n.{mutation in HGVS format}
* **Note:** Note.
* **Protein Name:** Name of the affected protein.
* **Sequence ID:** Unique sequence ID given by CovidOutcome2 pipeline.
* **User Sequence ID:** Sequence ID given by the user input

# Citation

Please kindly cite our paper to support further development:


[1]    Regina Kalcsevszki, András Horváth, Balázs Győrffy, Sándor Pongor, Balázs Ligeti,
       CovidOutcome2: a tool for SARS-CoV2 mutation identification and for disease severity prediction,
       bioRxiv 2022.07.01.496571; doi: https://doi.org/10.1101/2022.07.01.496571
       
```
@article {Kalcsevszki2022.07.01.496571,
    author = {Kalcsevszki, Regina and Horv{\'a}th, Andr{\'a}s and Gyorffy, Bal{\'a}zs and Pongor, S{\'a}ndor and Ligeti, Bal{\'a}zs},
    title = {CovidOutcome2: a tool for SARS-CoV2 mutation identification and for disease severity prediction},
    journal = {bioRxiv},
    year = {2022},
    doi = {10.1101/2022.07.01.496571},
    URL = {https://www.biorxiv.org/content/ early/2022/07/01/2022.07.01.496571},
    eprint = {https://www.biorxiv.org/content/early/2022/07/01/2022.07.01.496571.full.pdf}
}
```


[2]    Ádám Nagy, Balázs Ligeti, János Szebeni, Sándor Pongor, Balázs Győrffy, COVIDOUTCOME—estimating 
       COVID severity based on mutation signatures in the SARS-CoV-2 genome, Database, Volume 2021,
       2021, baab020, https://doi.org/10.1093/database/baab020


```
@article{10.1093/database/baab020,
    author = {Nagy, Ádám and Ligeti, Balázs and Szebeni, János and Pongor, Sándor and Győrffy, Balázs},
    title = "{COVIDOUTCOME—estimating COVID severity based on mutation signatures in the SARS-CoV-2 genome}",
    journal = {Database},
    volume = {2021},
    year = {2021},
    month = {06},
    issn = {1758-0463},
    doi = {10.1093/database/baab020},
    url = {https://doi.org/10.1093/database/baab020},
    note = {baab020},
    eprint = {https://academic.oup.com/database/article-pdf/doi/10.1093/database/baab020/38828465/baab020.pdf},
}
```