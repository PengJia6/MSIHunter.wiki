# Input and output
### Scan the microsatellites from reference genome (ScanMicosatellites.py)
The input of ScanMicosatellites.py is reference genome file, and the output is the information of the microsatellites in the genome.

        python ScanMicosatellites.py -r GRCh38.d1.vd1.fa -m GRCh38.d1.vd1.fa.microsatellites

* Format of the microsatellites file (GRCh38.d1.vd1.fa.microsatellites)

        ID,chr,pos,motif,motifLen,repeatTimes,prefix,suffix
        chr1_26453,chr1,26453,GT,2,6,TGTTA,TTGCT
        chr1_28588,chr1,28588,T,1,15,GGTGG,GCATC
        chr1_30867,chr1,30867,CT,2,12,TCTCC,CATTT
        chr1_30910,chr1,30910,TC,2,6,TCATT,GCTAT
   
        Notes:
            ID: the identification of the microsatellite
            chr: contig name of the microsatellite
            pos: position of the microsatellite
            motif: repeat unit 
            motifLen: repeat unit length
            repeatTimes: repeat times 
            prefix: the prefix sequence of the microsatellite 
            suffix: the suffix sequence of the microsatellite 
###  Select the discriminative Microsatellites (SelectDiscriminativeMS.py)
This step needs to be done according to the train cases, you need to provide the configure file of your train set information and the microsatellites you obtain from the previous step or the microsatellites on our github. 

        pyhton SelectDiscriminativeMS.py -i trainConfigure.csv -m GRCh38.d1.vd1.fa.microsatellites -o MSIHunterTrain
        Input: 
            ├── trainConfigure.csv  
            └── GRCh38.d1.vd1.fa.microsatellites

        Output:
            MSIHunterTrain
            ├── dis
            │   ├── TCGA-00-0001.dis
            │   ├── TCGA-00-0001.pro
            │   ├── TCGA-00-0002.dis
            │   ├── TCGA-00-0002.pro
            │   ├── TCGA-00-0003.dis
            │   ├── TCGA-00-0003.pro
            │   ├── TCGA-00-0004.dis
            │   └── TCGA-00-0004.pro
            ├── DiscriminativeLocis_TCGA-CRC.csv
            └── DiscriminativeLocis_TCGA-STAD.csv
       
* Format of the input configure file (trainConfigure.csv)

           caseId,bamPath,cancerType,MSI
           TCGA-00-0001,path/TCGA-00-0001.bam,TCGA-CRC,MSS
           TCGA-00-0002,path/TCGA-00-0002.bam,TCGA-CRC,MSI-H
           TCGA-00-0003,path/TCGA-00-0003.bam,TCGA-STAD,MSS
           TCGA-00-0004,path/TCGA-00-0004.bam,TCGA-STAD,MSI-H
* Format of the DiscriminativeLocis file (DiscriminativeLocis_TCGA-STAD.csv)

           ID,chr,pos,motif,motifLen,repeatTimes,prefix,suffix,threshold
           chr1_26453,chr1,26453,GT,2,6,TGTTA,TTGCT,0.0105
           chr1_28588,chr1,28588,T,1,15,GGTGG,GCATC,0.0325
           chr1_30910,chr1,30910,TC,2,6,TCATT,GCTAT,0.1252 

###  MSI Evaluation (MSIhunter.py)
This step you need to provide the input configure file and the micosatellites configure file to get the MSI result of the test cases.

    python MSIhunter.py -mc mirosatellitesConfig.csv -i inputConfig.csv -o MSIHunterResult

        Input: 
            ├── inputConfigure.csv  
            └── mirosatellitesConfig.csv

        Output:
            MSIHunterResult
            ├── detailInfo
            │   ├── TCGA-00-0011
            │   │   ├── TCGA-00-0011
            │   │   ├── TCGA-00-0011.dis
            │   │   └── TCGA-00-0011.pro
            │   └── TCGA-00-0011
            │       ├── TCGA-00-0012
            │       ├── TCGA-00-0012.dis
            │       └── TCGA-00-0012.pro
            └── Result.csv

* Format of the mirosatellites configure file (mirosatellitesConfig.csv)

           cancer,Discriminative_Microsatellites_path
           TCGA-CRC,MSIHunterTrain/TiscriminativeLocis_TCGA-CRC.csv
           TCGA-STAD,MSIHunterTrain/iscriminativeLocis_TCGA-STAD.csv

* Format of the input configure file (inputConfig.csv)

           caseId,bamPath,cancerType
           TCGA-00-0011,path/TCGA-00-0011.bam,TCGA-CRC
           TCGA-00-0012,path/TCGA-00-0012.bam,TCGA-STAD

* Format of the Result (Result.csv)

           caseId,bamPath,cancerType,MSIScore(%)
           TCGA-00-0011,path/TCGA-00-0011.bam,TCGA-CRC,32.1241
           TCGA-00-0012,path/TCGA-00-0012.bam,TCGA-STAD,1.0000

* Format of the distribution file (TCGA-00-0012.dis)

           chr1_26453
           11:1 12:3 13:31 14:5 15:2
           chr1_28588
           9:3 10:62 11:1
           chr1_30910
           8:1 9:5 10:45 11:1

* Format of the profile file (TCGA-00-0012.pro)
           id,chr,pos,motif,motifLen,repeatTimes,prefix,suffix,threshold,p
           chr1_26453,chr1,26453,GT,2,6,TGTTA,TTGCT,0.0105,0.2000
           chr1_28588,chr1,28588,T,1,15,GGTGG,GCATC,0.0325,0.3000
           chr1_30910,chr1,30910,TC,2,6,TCATT,GCTAT,0.1252,0.1100
           
* Format of the output file (TCGA-00-0011)

           CaseID: TCGA-00-0011
           TotalNumberOfMicrosatellites: 1000
           NumberOfInstableMicrosatellites: 500
           PercentageOfInstableMicrosatellite: 50.0000 %
