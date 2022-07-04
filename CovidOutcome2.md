# Overview
[CovidOutcome2](https://covidoutcome.bio-ml.com) is a SARS-CoV-2 mutation identification pipeline and a corresponding machine learning tool that is capable of predicting the outcome of the disease using the genome information and the age of a given patient.

Our research goal was to apply state-of-the-art machine learning techniques to reveal and predict such possible links between the mutation status and the outcome. 

The model is based on 67708 SARS-CoV-2 genomes and corresponding patient data from the GISAID database. After rigorous data cleaning and preprocessing the machine learning models were trained with not only the single nucleotide substitutions, but mutations affecting UTR regions as well. The training set was further stratified to time-periods and age groups.

It also provides a prediction pipeline, where one can predict the outcome of the disease from a genome sample. The uploaded genome is analyzed and a prediction is made by one of the suitable models based on the user’s choice. Next to the prediction, we also output the found annotated mutations for the sample.

# Training pipeline
<p align="center">
<img src="https://user-images.githubusercontent.com/18504544/162149890-a25c1e6f-56f3-4ea7-ac85-0b156873a78d.jpeg" width="850"/>
</p>

## Data
The SARS-CoV-2 samples are downloaded from the GISAID database. The samples that have patient status information and were uploaded to the database between 01/01/2020 and 12/31/2021 are used in the train set generation. Patient statuses are mapped to severe and mild values; severe and deceased patient statuses are mapped to severe, non-hospitalized and asymptomatic samples are mapped to mild. Samples with hospitalized or other patient statuses are filtered out, as well as samples with invalid patient age or non-human host.

The NCBI SARS-CoV-2  (hCoV-19/Wuhan/WIV04/2019) genome was used as a reference genome in the quality control and the mutation detection part of the pipeline. The annotations were found by SNPEff with reference id NC_045512.2.

## Quality check

The sequence IDs are replaced with unique IDs. Sequences that do not match the following prerequisites were filtered out:

* The length of the sequences: 5-35000 bases.
* The ACGT ratio of the sequences is higher than 0.95.
* The congruence score of the alignment to the reference genome is higher than 0.75.

The congruence score is calculated based on a Mummer alignment of the sequences to the reference genome. The congruence score is calculated as 1 - (D + F) / l, where D is the number of different nucleotides from the reference, F is how many more bases the sequence has than the reference, and l is the length of the reference.

## Mutation detection

The mutation calling starts with running MAFFT to align the sequences in the fasta files with the reference sequence. Based on the alignment, SNV-s and indels are called for each sample, then subsequent mutations are grouped together. Large insertions and deletions at the beginning and at the end of the genome are filtered out, and an aggregated mutation table is generated.

The aggregated mutation table is converted to VCF format, and it is annotated with SNPEff based on the reference genome. The annotations are converted to standard mutation form:

* in case of coding regions: {protein name}_{mutation in HGVS format}
* in case of UTR regions: {protein name before}-{protein name after}_n.{mutation in HGVS format}

The synonym and rare mutations - that appeared less than 10% of the severe samples and less than 10% of the mild samples -  are filtered out. 251 mutations were kept including insertions, deletions and substractions in the coding and non-coding regions. The neighboring SNVs are grouped together as one mutation.

# Models

## CovidOutcome with Jadbio including age
<p align="center">
<img src="https://user-images.githubusercontent.com/18504544/162149979-0865d5fc-679e-4a05-86e8-f8c5b37a0e17.png" width="900"/>
</p>

The training set includes 5892 severe and 5892 mild samples, with 251 mutations and the age of the patient as the features.

The training data is stratified on the collection date of the sample, meaning that for each severe sample a mild sample is chosen to the training set that is collected in the same quarter as the severe sample.

Statistically Equivalent Signature (SES) algorithm (with hyper-parameters: maxK = 2, alpha = 0.05 and budget = 3 * nvars) is used for feature selection. The number of selected features is 25.

Ridge Logistic Regression (with penalty hyper-parameter lambda = 1.0) is used for prediction. The target of the prediction is the cohort (mild or severe) of the sample, 1 meaning severe, 0 meaning mild. The relative strength of the predictors based on the logistic model is shown in the following figure.

<p align="center">
<img src="https://user-images.githubusercontent.com/18504544/162150280-80a3f82f-4e5d-49ec-a8fb-92faf411e03b.png" width="1000"/>
</p>

The ROC of the final model and the density plot of the cross-validated predicted probability of belonging to a specific class against the actual class of the samples are shown in the next figures.

<p align="center">
<img src="https://user-images.githubusercontent.com/18504544/162150344-d9ba9b39-dfb1-4ccf-9c62-6421af73c190.png" width="450"/> <img src="https://user-images.githubusercontent.com/18504544/162150368-9b259da5-511b-4d5a-afd8-4c9952586421.png" width="700"/>
</p>

## CovidOutcome with Jadbio excluding age
<p align="center">
<img src="https://user-images.githubusercontent.com/18504544/162150435-90f5244d-99d6-4741-98e9-3733b784e510.png" width="850"/>
</p>

The training set includes 5271 severe and 5271 mild samples, with 251 mutations as the features. 

The training data is stratified on the collection date of the sample and the age category of the patient (0-39, 40-49, 50-59, 60-69, 70-79, 80-89, 90-), meaning for each severe sample a mild sample is chosen to the training set that is collected in the same quarter and from the same age category as the severe sample.

Statistically Equivalent Signature (SES) algorithm (with hyper-parameters: maxK = 2, alpha = 0.05 and budget = 3 * nvars) is used for feature selection. The number of selected features is 25.

Ridge Logistic Regression (with penalty hyper-parameter lambda = 1.0) is used for prediction. The target of the prediction is the cohort (mild or severe) of the sample, 1 meaning severe 0 meaning mild. The relative strength of the predictors based on the logistic model is shown in the following figure.

<p align="center">
<img src="https://user-images.githubusercontent.com/18504544/162152606-3e125fdc-9f09-43b1-8ef0-fae6d8d08fc7.png" width="1000"/>
</p>

The ROC of the final model and the density plot of the cross-validated predicted probability of belonging to a specific class against the actual class of the samples are shown in the next figures.

<p align="center">
<img src="https://user-images.githubusercontent.com/18504544/162152761-e7d3cc31-d650-4c14-9649-e6d037263c28.png" width="450"/> <img src="https://user-images.githubusercontent.com/18504544/162150509-c1b9c469-225d-401d-a85c-bc2b596e7b66.png" width="700"/>
</p>

## Model: CovidOutcome with deep learning including age

<p align="center">
<img src="https://user-images.githubusercontent.com/18504544/176853744-2c572ecd-a3af-47bc-b4de-e6e58bbbb7d0.jpeg" width="850"/>
</p>

The training set includes 5892 severe and 5892 mild samples, with 251 mutations and the age of the patient as the features.

The training data is stratified on the collection date of the sample, meaning that for each severe sample a mild sample is chosen to the training set that is collected in the same quarter as the severe sample.

We applied a fully connected, multilayer neural network consisting of 7 layers of linear layers with ReLU activation functions. For each sample <i> i</i> the output of the <i> j+1</i> layer <i> h<sub>i</sub><sup>(j+1)</sup></i> is defined as a nonlinear function of the output of the <i>j</i>-th layer as <i> h<sub>i</sub><sup>(j+1)</sup> = Relu(Linear(h<sub>i</sub><sup>(j)</sup>)</I>, where <i> Linear(h<sub>i</sub><sup>(j)</sup>)</i> is the linear function defined as: <i> W<sup>(j)</sup> x h<sub>i</sub><sup>(j)</sup> + b<sub>i</sub><sup>(j)</sup></I>, and Relu is the rectified linear activation function, <i>W<sup>(j)</sup></i> is the input weights of the neuron, and b<sup>(j)</sup> is the bias vector. The number of neurons in each layer was &#123;251, 256, 256, 256, 128, 64, 32&#125;. The models were trained with batch size 128, via 500 epoch, binary cross entropy with logit loss, were optimized with Adam optimizer and were implemented using PyTorch library.

## Model: Model: CovidOutcome with deep learning excluding age

<p align="center">
<img src="https://user-images.githubusercontent.com/18504544/176853609-674b7625-b6f8-4145-96c0-24d23cdff10e.jpeg" width="850"/>
</p>

The training set includes 5271 severe and 5271 mild samples, with 251 mutations as the features.

The training data is stratified on the collection date of the sample and the age category of the patient (0-39, 40-49, 50-59, 60-69, 70-79, 80-89, 90-), meaning for each severe sample a mild sample is chosen to the training set that is collected in the same quarter and from the same age category as the severe sample.

We applied a fully connected, multilayer neural network consisting of 7 layers of linear layers with ReLU activation functions. For each sample <i> i</i> the output of the <i> j+1</i> layer <i> h<sub>i</sub><sup>(j+1)</sup></i> is defined as a nonlinear function of the output of the <i>j</i>-th layer as <i> h<sub>i</sub><sup>(j+1)</sup> = Relu(Linear(h<sub>i</sub><sup>(j)</sup>)</I>, where <i> Linear(h<sub>i</sub><sup>(j)</sup>)</i> is the linear function defined as: <i> W<sup>(j)</sup> x h<sub>i</sub><sup>(j)</sup> + b<sub>i</sub><sup>(j)</sup></I>, and Relu is the rectified linear activation function, <i>W<sup>(j)</sup></i> is the input weights of the neuron, and b<sup>(j)</sup> is the bias vector. The number of neurons in each layer was &#123;251, 256, 256, 256, 128, 64, 32&#125;. The models were trained with batch size 128, via 500 epoch, binary cross entropy with logit loss, were optimized with Adam optimizer and were implemented using PyTorch library.

# Comparison of the models

The estimated model performances (Area under ROC and prediction accuracy) using 10-repeated 10 fold cross validation are shown in the following table.
              </p>
              <table>
                <tr>
                  <td>Model</td>
                  <td>Algorithms</td>
                  <td>AUC</td>
                  <td>Accuracy</td>
                </tr>
                <tr>
                  <td>CovidOutcome with Jadbio including age</td>
                  <td>Statistically Equivalent Signature / Ridge Logistic Regression</td>
                  <td>0.88</td>
                  <td>0.81</td>
                </tr>
                <tr>
                  <td>CovidOutcome with Jadbio excluding age</td>
                  <td>Statistically Equivalent Signature / Ridge Logistic Regression</td>
                  <td>0.75</td>
                  <td>0.67</td>
                </tr>
                <tr>
                  <td>CovidOutcome with deepl learning including age</td>
                  <td>Fully connected, multilayer neural network</td>
                  <td>0.89</td>
                  <td>0.82</td>
                </tr>
                <tr>
                  <td>CovidOutcome with deepl learning excluding age</td>
                  <td>Fully connected, multilayer neural network</td>
                  <td>0.83</td>
                  <td>0.75</td>
                </tr>
              </table>

# Prediction pipeline

<p align="center">
<img src="https://user-images.githubusercontent.com/18504544/162150081-0da00c38-db84-4371-adc6-4be899e0e2ed.jpeg" width="500"/>
</p>

The prediction pipeline uses the same quality check and mutation detection steps as the training pipeline on the input sequences.

If age data is added, ‘CovidOutcome including age’ model, if not, ‘CovidOutcome excluding age’ model is used on the detected mutations resulting a prediction value for each sample.
 
The prediction values are classified as the following:

* 0-0.2 high confidence mild
* 0.2-0.4 low confidence mild
* 0.4-0.6 undefined
* 0.6-0.8 low confidence severe
* 0.8-1 high confidence severe

# Limitations

As many studies showed from the start of the covid-19 pandemic, the main factor of the outcome of the disease is the age of the patient. We trained on data that included the patient’s age as well as on data that was stratified to age groups. We found that excluding age from the data, the models reached significantly lower performance (accuracy of 0.826 versus 0.714). This shows that the mutations present in the virus affects the outcome much less than the patient's age.

Analyzing the metadata of the samples, we found that the ratio of severe samples of all samples are highly variable over the countries. For example, the ratio of severe samples is much lower in France (0.004) than in Italy (0.1112) in the studied samples. The models have found some mutations that are mostly prevalent in countries that’s severe ratio is significantly different than the average (0.0895), for example, NSP2 K81N or NS3a P104dup. We can not conclude whether these mutations play a role in the disease outcome or not.

As any other machine learning technique, our models are also limited to the data they were trained on. They can predict on newer data only with limitations. They can not foresee new mutations and variants. This is a great drawback considering the reported mutability of SARS-Cov-2. Frequently updating the models with the inclusion of new samples could resolve this problem at least partly.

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

