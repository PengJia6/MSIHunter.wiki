
Welcome to the MSIhunter wiki!

# What is MSIhunter?
MSIhunter is a Python program for Microsatellites Instability (MSI) detection using only tumor next generation sequencing data and accepts the whole genome sequencing, who exome sequencing and target region sequencing data to do MSI test. First of all, MSIhunter need some cancer samples with MSI status and sequencing data to train the program, then MSIhunter give a set of discriminative microsatellite regions and corresponding instable threshold from this kind of cancer and sequencing strategy.
Given a set of tumor sequencing sample data with matched MSI status from same sequencing strategy, MSI first build 

If you want to know more detail about MSIHunter,please visit the page [Introduction of MSIHunter](https://github.com/PengJia6/MSIHunter/wiki/Introduction-of-MSIHunter)


# Requirement
If you want to use MSIhunter, you need python3 with pysam,numpy, pandas and scipy.
# Usage

     Version 0.1
     python script.py [options]

  ### SelectDiscriminativeMS.py [options]

     Select discriminative microsatellites for each type of tumor.

     optional arguments:
       -h,  --help            
               show this help message and exit
       -train  --train_set_for_sites_selection  <string>
               train set information [required]
       -w,  --workspace  <string>
               prefix of the output [required]
       -m,  --Microsatellite <string>
               path of the Microsatellite [required]
       -t,  --threads <int>
               Number of additional threads to use [default:4]
       -q,  --minimum_mapping_quality <int>
               minimum mapping quality of read [default:20]
       -s,  --minimum_support_reads <int>
               minimum support reads of an available microsatellite [default:20]

  ### MSIhunter.py [options]
     Evaluate MSI using only tumor sequencing data
     optional arguments:
       -h,  --help            
               show this help message and exit
       -i,  --input_configure_file <string>
               The path of input configure files [required]
       -w,  --workspace <string>
               prefix of the output [required]
       -m,  --Microsatellite_configure <string>
               path of the Microsatellite configure files [required]
       -t,  --threads <int>
               Number of additional threads to use [default:4]
       -q,  --minimum_mapping_quality <int>
               minimum mapping quality of read [default:20]
       -s,  --minimum_support_reads <int>
               minimum support reads of an available microsatellite [default:20]



# Quick start
Step 1: download the python script from the github 

        git clone https://github.com/PengJia6/MSIHunter.git

Step 2: Select the discriminative Microsatellites for each cancer type.For same cancer,same sequencing region, this step only need to be done once. 

        pyhton path/to/MSIHunter/src/SelectDiscriminativeMS.py -train trainInfo.csv -m microsatellites_GRch38.csv -w MSIHunterTrain -t 3  2> output.e 1>output.o

Step 3: MSI detection 

        python path/to/MSIhunter/src/MSIHunter.py -m path/to/MSIHunter/data/XXX.csv -i train.csv -o prefix 2>output.e 1>output.o


