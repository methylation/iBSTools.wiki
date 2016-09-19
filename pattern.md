**pattern** help you get methylation patterns from methylation level files(BS-Seq),
**pattern** require ".wig" format and individual files.(If not ".wig",please use the tool "towig" at first)

wig format must like this (chr1.wig):
```
track type=wiggle_0 name="Methylation Level" visibility=full color=20,150,20 altColor=150,20,20 windowingFunction=mean
variableStep chrom=chr1
3003660 1
3004613 0.87804
3004636 0.86956
```


* **USAGE: ** pattern [OPTION] [-i <folder>] [-o <folder>]
* **ARGUMENTS: **
* **--help,--man,-h: **display the helpfile.
* OPTION:
        -hs_string
                                the threshold of hotspot for methylation, unmethylation, semi-methylation. DEFAULT is 4,4,4
 I/O:
        -n,--name
                                (REQUIRED) The sample name. like H1, IMR90 and so on. 
        -i,--ind
                                (REQUIRED) The input directory, requires ".wig" format and individual files for each chromosome.
        -o,--outdir
                                (REQUIRED) The output directory.
 
-------------------
EXAMPLE:
 BRIEF:
        pattern -i H1_wig/ -o H1_pattern/ -n H1
          get methylation patterns from "H1_wig/".
 
 VERBOSE:
        pattern -hs_string 6,4,4 -indir IMR90_wig/ -outdir IMR90_pattern/
          get methylation patterns from "IMR90_wig/".The hotspot threshold for methylation is 6,the hotspot threshold for 
          unmethylation is 4,and the hotspot threshold for semi-methylation is 4.
 OUTPUT:
        the output will like this(chr1.bed):
                Chr     Start   End     Pattern Length  Mean    Var     P_value
                chr1    722980  725040 FMR      2060    0.8248  0.0328  0.0313
                chr1    725270  725506  IMR     236     0.5986  0.0696  0.0000
                chr1    725561  761445  FMR      35884   0.8919  0.0375  0.0346
                chr1    762113  763090  UMR     977     0.0386  0.0070  0.0000