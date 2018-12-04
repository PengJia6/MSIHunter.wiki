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
### SelectDiscriminativeMS.py 
This step needs to be done according to the train cases, you need to provide the configure file of your train set information and the microsatellites you obtain from the previous step or the microsatellites on our github. 
