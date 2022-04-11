# Table of content



# Overview
[CovidOutcome](https://covidoutcome.bio-ml.com) is a SARS-CoV-2 mutation identification pipeline and a corresponding machine learning tool that is capable of predicting the outcome of the disease using the genome information and the age of a given patient.

# Installation
The covidoutcome is available as a standalone version as well web application. Currently we provide the CovidOutcome via the conda package manager and as a simple python program. 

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
 
 For detailed descrition about the outputs, please see the [documentation](https://github.com/bio-apps/covid-outcome/wiki/Documentation). 
 
 
 Using the provided example data and configuration:
 ```
 covid-outcome/bin/covidoutcome.py --config covid-outcome/data/PipelineConfig.yml \
  covid-server-app/data/test_data/samples_for_prediction_viz.fasta ./outcome
```

# Requirements
The CovidOutcome uses 3 external softwares snpEFF, MAFFT and MUMmer. These softwares should be available in ```PATH```. Currently it is provided by bio-conda. If you use the package directly, not via conda or docker then either install these softwares separately and add to ```PATH``` and modify the configuration file if needed.
The memory and cpu requirements heavily depends on the input size. If you need prediction or mutation calling for large set of sequences (N>50000) we recommend to create multiple batch with size of 1000 or 10000 depending the available resources. 


# Pipeline





**Arguments:**

* `session ID:` unique session ID string

## Input file

## Output

## Configuration file
Configurations are in data/Config.yml. The following values should be changed based on where are the needed programs on the system:
* InputQC / CongruenceQC / MummerPath
* MulipleAlignment / MAFFTPath
* MutationCalling / snp_eff_command
* MachineLearning / jadbio_executor


**Arguments:**

* `session ID:` unique session ID string

* `raw_sequence_data:` Sequence data fasta in string

**Returns:**

* Session ID in string.

## check_input_sequences

Filters out the sequences given in the session that do not match the prerequisites.

**Arguments:**

* `input_id:` Session ID

**Returns:**

* Sequence QC table in pandas dataframe.

The default prerequisites:

* Maximum number of sequences in the file: 100
* Minimum number of sequences in the file: 1
* The length of the sequences: 5-35000 bases
* The congruence score of the alignment to the reference genome is higher than 0.75.

If the IDs of the records in the fasta file are not unique, unique IDs are generated for each sequence.

The congruence score is calculated based on a Mummer alignment of the sequences to the reference genome. The congurence score is calulated as 1 - (D + F) / l, where D is the number of different nucleotides from the reference, F is how many more bases the sequence has than the reference and l is the length of the reference.

## mutation_calling_procedure

Runs mutation calling for the sequences given in the session.

**Arguments:**

* `input_id:` Session ID

Returns:

* Mutation table in pandas dataframe.

It runs MAFFT to align the sequences in the fasta file with the reference sequence (hCoV-19/Wuhan/WIV04/2019). Based on the alignment, SNV-s and indels are called for each sample, then subsequent mutations are grouped together. Large insertions and deletions at beginning and at the end of the genome are filtered out, and an aggregated mutation table is generated.

The aggregated mutation table is converted to VCF format, and it is annotated with SNPEff based on the reference genome (NC_045512.2). The annotations are converted to standard mutation form:

* in case of coding regions: {protein name}_{mutation in HGVS format}
* in case of UTR regions: {protein name before}-{protein name after}_n.{mutation in HGVS format}

## adding_age_information

Adding age data for sequences given in the session.

**Arguments:**

* `input_id:` Session ID

* `age_list:` List of integers in order of the sequences given in raw_sequence_data

**Returns:**

* Age table in pandas dataframe. Columns: user_seq_id, sequence_id, age.

## evaluate_ml_model

Predicts outcomes for the sequences given in the session.

**Arguments:**

* `input_id:` Session ID

* `ml_model_type:` ‘automl’ or ‘deep’

**Returns:**

* ML table in pandas dataframe.

Checks whether age data is given for the samples and choses model of the given type that includes age or not includes age. The model's features are selected from the annotated mutations and the model is evaluated on the samples, resulting in a prediction for the disease output.

# Example

After setup, to run CovidOutcome on the provided example sample files, the following code can be run.
    
    # Imports

    import os
    from os.path import join
    import sys

    # Path setup

    base_path = join(os.getcwd())
    os.environ['BASEPATH'] = base_path
    os.environ['COVIDCONFIG'] = join(base_path, "data/Config.yml")

    # Importing CovidOutcome

    sys.path.insert(0,'bin/')
    from CovidOutcome import *

    # Input files

    fasta_input_file = join(base_path, "data/example/samples.fasta")
    sequences = open(fasta_input_file).read()

    age_input_file = join(base_path, "data/example/samples.age.txt")
    with open(age_input_file) as af:
        age_list = af.readlines()
    
    # Running CovidOutcome prediction pipeline
 
    session_id = "example"
    os.makedirs(join(base_path, "results/outcomes", session_id), exist_ok=True)

    add_new_session(session_id, sequences)
    qc = check_input_sequences(session_id)
    mutdata = mutation_calling_procedure(session_id)
    adding_age_information(session_id, age_list)
    ml_table = evaluate_ml_model(session_id)

# Outputs

CouvidOutcome outputs the results in table format. The column descriptions of the result tables are shown below.

## ML Table

The output ML Table contains information about the prediction for each sample.

* **User ID:** Sequence ID given by the user input.
* **Age:** Age information if it is given by the user.
* **Mild Prediction Score:** Probability whether the outcome is mild.
* **Prediction Score:** Probability whether the outcome is severe.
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

* **User ID:** Sequence ID given by the user input.
* **Sequence Length:** Length of the sequence.
* **Sequence Header:** Fasta header of the sequence.
* **Sequence ID:** Unique sequence ID given by CovidOutcome pipeline.
* **Ids:** OK, if Sequence ID is given.
* **Uppercase:** OK, if the sequence is changed to uppercase characters.
* **Sequence Length:** OK, if the sequence length is appropriate (default: 0-35000).
* **ACTG Proportion:** OK, if the ratio ACTG characters in the sequence is high .óenough (default: 0.95).
* **GC Content:** OK, if the GC content of the sequence is appropriate (default: 0-100).
* **Congruence:** OK, if the congruence score of the sequence is high enough (default: 0.75). 
* **Summary:** OK, if all checks are OK.

## Mutation Table

The output Mutation Table contains information about the annotated mutations that were found in the input sequences.

* **#CDS Position / Length:** Position and number of coding bases (one based includes START and STOP codons).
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
* **Sequence ID:** Unique sequence ID given by CovidOutcome pipeline.
* **User Sequence ID:** Sequence ID given by the user input

# Citation

Please kindly cite our papers to support further development:
```
[1]    Nagy, Á., Ligeti, B., Szebeni, J., Pongor, S., & Gyrffy, B. (2021).
       COVIDOUTCOME—estimating COVID severity based on mutation signatures in 
       the SARS-CoV-2 genome. Database, 2021. 
```