# Output

ScanNeo2 returns its output files in the `results/<name/of/sample>` folder (as specified in the config file) with the following structure:
```
results/<name/of/sample>
  - dnaseq
    - align
    - qualitycontrol
    - reads
    - indel 
  - rnaseq 
    - align
    - altsplicing
    - indel
    - exitron
    - qualitycontrol
    - reads
  - variants
  - annotation
  - hla
  - priorization
```


## PRE-PROCESSING

### Quality Control

### Pre-processed reads

## HLA

This folder contains the results of the HLA genotyping. Here, the files `mhc-I.txt` and `mhc-II.txt` contain the alleles for MHC class I and class II, respectively.

e.g., 
```
HLA-A*68:01
HLA-B*15:07
HLA-C*07:04
HLA-A*02:01
HLA-C*03:03
HLA-B*44:02
```

Note: This is the same format as in 



## ALIGNMENT

## VARIANT CALLING

### ALTERNATIVE SPLICING

### EXITRON

### INDEL/SNVs

### NEOANTIGEN PRIORITIZATION

In the prioritization, the actual output files are generated which are located in `results/<sample_name>/prioritization/` and include the files `variant_effects.txt` and `neoepitopes.txt`.














# Neoantigens

