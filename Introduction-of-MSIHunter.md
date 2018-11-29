MSIhunter is a python program for Microsatellites Instability (MSI) Evaluation using only tumor next generation sequencing data and accepts the whole genome sequencing, whole exome sequencing and target region sequencing data to do MSI evaluation.
First of all, MSIhunter need some cancer cases with MSI status and sequencing data to get a set of discriminative microsatellites for a specific kind of cancer. If you don't have enough cases to get your own microsatellites, we provide some discriminative microsatellites for colorectal, gastric and endometrial cancer, you can download them from our [MSIhunter github repositorie](https://github.com/PengJia6/MSIHunter).and you can also 

 and  MSIhunter will give a set of discriminative microsatellite regions and corresponding instable threshold from this kind of cancer and sequencing strategy in this step. 
Given a set of tumor sequencing sample data with matched MSI status from same sequencing strategy, MSI first build 
