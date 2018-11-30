# General introduction 

MSIhunter is a python program for Microsatellites Instability (MSI) Evaluation using only tumor next generation sequencing data and accepts the whole genome sequencing, whole exome sequencing and target region sequencing data to do MSI evaluation.

Fisrt, MSIhunter needs to scan the whole genome or the genome region you are interested in to get the location, repeat unit, repeat length and other information of microsatellites. Second, you need some cancer cases with MSI status ( Here, the MSI status could be evaluated by PCR,click [here](https://www.ncbi.nlm.nih.gov/gtr/tests/514558/overview/) for more detail information ) and sequencing data to get a set of discriminative microsatellites and their thresholds for a specific kind of cancer. Then, you can evaluate the MSI using sequencing data and the discriminative microsatellites you selected.

# Features of MSIhunter

* MSIhunter uses only tumor sequencing data to evaluate this MSI without its matched normal control.
* MSIhunter selectes a set of discriminative microsatellites instead of all micosatellites covered by sequencing reads to evaluate MSI of cancer sample.
* For each microsatellite, MSI evaluate its stability using the probability model of multinomial distribution.
* The sensitivity and specificity of MSIhunter are very high, and time and computing resources cost are very low.
 
# Principles of MSIhunter

## Evaluate of the stability of a microsatellite.
## Selecte the discriminative microsatellites
## Evaluate the MSI








First of all, MSIhunter need some cancer cases with MSI status (Here, the MSI status could be evaluated by PCR,click [here](https://www.ncbi.nlm.nih.gov/gtr/tests/514558/overview/) for more detail information) and sequencing data to get a set of discriminative microsatellites for a specific kind of cancer. If you don't have enough cases to get your own microsatellites, you can use the dicriminative microsatellites provided for colorectal, gastric and endometrial cancer on our [MSIhunter github repositorie](https://github.com/PengJia6/MSIHunter).



 and  MSIhunter will give a set of discriminative microsatellite regions and corresponding instable threshold from this kind of cancer and sequencing strategy in this step. 
Given a set of tumor sequencing sample data with matched MSI status from same sequencing strategy, MSI first build 

