
Welcome to the MSIhunter wiki!

# What is MSIhunter?
MSIhunter is a Python program for Microsatellites Instability (MSI) detection using only tumor next generation sequencing data and accepting the whole genome sequencing, whole exome sequencing and target region sequencing data to do MSI evaluation. 

For more details about MSIHunter,please visit the page [Introduction of MSIHunter](https://github.com/PengJia6/MSIHunter/wiki/Introduction-of-MSIHunter)


# Requirement
If you want to use MSIhunter, you need python3 with pysam,numpy, pandas,numba and scipy.
# Usage

     Version 0.1
     python script.py [options]

  ### python ScanMicosatellites.py [options]
     
     Scan the reference genome to get microsatellites

     optional arguments:

       -h,  --help            
               show this help message and exit
       -r,  --reference REFERENCE <string>
               path of reference file [required]
       -m,  --microsatellites <string>
               path of output microsatellites [required]
       --maximal_repeat_unit_size <int>
               maximal repeat unit size [default: 5]
       --context_length <int>
               size of prefix and suffix in output [default: 5]
       --minimum_repeat_times <string>
               minimum repeat times of microsatellites [default: 1-1:10;2-5:5]
       -t,  --threads <int>
               umber of additional threads to use [default: 1]


  ### python SelectDiscriminativeMS.py [options]

     Select discriminative microsatellites for each type of tumor.

     optional arguments:
       -h,  --help            
               show this help message and exit
       -i,  --input_configure <string>
               information of train set [required]
       -o,  --workspace  <string>
               prefix of the output [required]
       -m,  --microsatellite <string>
               path of the Microsatellite [required]
       -t,  --threads <int>
               Number of additional threads to use [default:4]
       -q,  --minimum_mapping_quality <int>
               minimum mapping quality of read [default:20]
       -s,  --minimum_support_reads <int>
               minimum support reads of an available microsatellite [default:20]

  ### python MSIhunter.py [options]

     Evaluate MSI using only tumor sequencing data

     optional arguments:
       -h,  --help            
               show this help message and exit
       -i,  --input_configure <string>
               The path of input configure files [required]
       -w,  --workspace <string>
               prefix of the output [required]
       -mc, --microsatellite_configure <string>
               path of the Microsatellite configure files [required]
       -t,  --threads <int>
               number of additional threads to use [default:4]
       -q,  --minimum_mapping_quality <int>
               minimum mapping quality of read [default:20]
       -s,  --minimum_support_reads <int>
               minimum support reads of an available microsatellite [default:20]



# Quick start

**Step 1: Prepare the environment**
      
Make sure you have python3 with pysam,numpy, pandas and scipy in your environment,if not, you will need to install these packages using pip or conda:

        Using pip: pip install pysam numpy scipy numba pandas
        Using conda: conda install pysam numpy scipy numba pandas 
**Step 2: Download the python script and data from the github**

        git clone https://github.com/PengJia6/MSIHunter.git

**Step 3: Scan the microsatellites from reference genome**

First, you need to scan the reference genome to get all microsatellites of the whole genome or you sequencing regions, after this you will get the infomation of each microsatellites. You can download the microsatellites infomation of GRCh38.d1.vd1 on our github directly if you use this reference genome version.

        python ScanMicosatellites.py -r GRCh38.d1.vd1.fa -m GRCh38.d1.vd1.fa.microsatellites

**Step 4: Select the discriminative Microsatellites for each cancer type.**

For the same cancer, this step only need to be done once. This step needs some cases that you know the MSI status, and we recommend that both MSI positive (MSI-H) and MSI (MSI-L/MSS) negative you use in this step should be more than 20, under this circumstance, you will get more reliable results.

        pyhton path/to/MSIHunter/src/SelectDiscriminativeMS.py -i trainInfo.csv -m microsatellites_GRch38.csv -o MSIHunterTrain

If you don't have enough data to do this step you can use the discriminative Microsatellites selected by us. We provide the results of colorectal, gastric and endometrial cancer, and the training data is from TCGA.

**Step 5: MSI Evaluation**

        python path/to/MSIhunter/src/MSIhunter.py -mc mirosatellitesConfig.csv -i inputConfig.csv -o prefix

# Input and output
### ScanMicosatellites.py 
The input of ScanMicosatellites.py is reference genome file, and the output is the information of the microsatellites in the genome.
* Format of the microsatellites file

        ID,chr,pos,motif,motifLen,repeatTimes,prefix,suffix
        chr1_26453,chr1,26453,GT,2,6,TGTTA,TTGCT
        chr1_28588,chr1,28588,T,1,15,GGTGG,GCATC
        chr1_30867,chr1,30867,CT,2,12,TCTCC,CATTT
        chr1_30910,chr1,30910,TC,2,6,TCATT,GCTAT
        chr1_30935,chr1,30935,TC,2,6,ATTTT,TTTCT
        chr1_31719,chr1,31719,A,1,14,CTCAG,GTACT
        chr1_31807,chr1,31807,AC,2,5,AATAT,CACAT
        chr1_33449,chr1,33449,A,1,15,CCATT,GGACC
        chr1_33530,chr1,33530,T,1,11,TTTTC,ATATA


        Notes:
            ID: the identification of the microsatellite
            chr: contig name of the microsatellite
            pos: position of the microsatellite
            motif: repeat unit 
            motifLen: repeat unit length
            repeatTimes:repeat unit times 
            prefix:
            suffix


 







