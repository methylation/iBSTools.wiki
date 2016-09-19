**towig** is a tool which help you convert mutiple methylation level file into uniform wiggle format(.wig).
>1. wiggle format could be used to visualize on UCSC or IGV.
>2. More detail information about wiggle format see in [UCSC Genome Browser: Wiggle Track Format (WIG)](http://genome.ucsc.edu/goldenPath/help/wiggle.html).

**towig** provides four types of inputs.

1. bismark. 
2. bsmap.
3. TCGA.
4. user custom.

---
###Parameters 
* **-t,--type:** input methylation type. Must be one of "bismark", "bsmap", "TCGA" or "custom". Default: custom. [REQUIRED]
* **-n,--name:** The sample name. like H1, IMR90 and so on. [REQUIRED]
* **-i,--infile:** The input methy file. [REQUIRED]
* **-r,--reference:** The path of reference genome.[REQUIRED]
* **-o,--outdir:** The output directory.[REQUIRED]

---
###1. bismark
You can use the following command covert ".cov" into ".wig". 
```
towig -t bismark -n H1 -r hg19.fa -i H1_bt2.bismark.cov -o H1_wig
```
Methylation coverage file(.cov) comes from `bismark` will like this:
```
chrY    1345986 1345986 100     1       0
chrY    1346013 1346013 100     1       0
chrY    1641885 1641885 100     1       0
chrY    1641905 1641905 100     1       0
chrY    1641949 1641949 100     1       0
```

###2. bsmap
You can use the following command covert ".cov" into ".wig". 
```
towig -t bsmap -n H1 -r hg19.fa -i H1_methy.txt -o H1_wig
```
Methylation level file(.cov) comes from `bsmap` will like this:
```

```
###3. TCGA
You can use the following command covert ".cov" into ".wig". 
```
towig -t TCGA -n BRCA -r hg19.fa -i BRCA_CG.bed -o BRCA_wig
```
Methylation level file(.bed) comes from TCGA will like this:
```
chr1    10470   10471   .       500     .       50.00   4
chr1    10483   10484   .       700     .       70.00   10
chr1    10488   10489   .       888     .       88.89   9
chr1    10492   10493   .       900     .       90.00   10
chr1    10496   10497   .       900     .       90.00   10
```

###4. user custom
Other files which come from GEO file or other BS-seq alignment tools also could be converted into wiggle format.