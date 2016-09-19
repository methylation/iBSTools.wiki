[TOC]

`towig` is a tool which help you convert mutiple methylation level file into uniform format(.wig).

`towig` provides four types of inputs.
* bismark.
* bsmap.
* TCGA.
* user custom.

####1. bismark
You can use `towig -t bismark -n H1 -r hg19.fa -i H1_bt2.bismark.cov -o H1_wig`.Methylation level file(.cov) comes from `bismark` will like this:
```
chrY    1345986 1345986 100     1       0
chrY    1346013 1346013 100     1       0
chrY    1641885 1641885 100     1       0
chrY    1641905 1641905 100     1       0
chrY    1641949 1641949 100     1       0
```

####2. bsmap

####3. TCGA

####4. user custom
