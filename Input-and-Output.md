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