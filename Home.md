
Welcome to the MSIHunter wiki!

# What is MSIhunter?
If you want to know more detail about MSIHunter,please visit the page [Introduction of MSIHunter](https://github.com/PengJia6/MSIHunter/wiki/Introduction-of-MSIHunter)


# Requirement
If you want to use MSIhunter, you need python3 with pysam,numpy, pandas and scipy.
# Quick start
Step 1: download the python script from the github 

        git clone [https://github.com/PengJia6/MSIHunter.git](https://github.com/PengJia6/MSIHunter.git)

Step 2: Select the discriminative Microsatellites for each cancer type.For same cancer,same sequencing region, this step only need to be done once. 
        
        pyhton path/to/MSIHunter/src/SelectDiscriminativeMS.py -train trainInfo.csv -m microsatellites_GRch38.csv -w MSIHunterTrain -t 3  2> output.e 1>output.o

Step 3: MSI detection 

        python path/to/MSIHunter/src/MSIHunter.py -m path/to/MSIHunter/data/XXX.csv -i sample.bam -o prefix


