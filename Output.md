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

In the prioritization, the output files are generated in `results/<name/of/sample>/prioritization/` and include `variant_effects.txt` and individual files for predicted MHC classes (e.g., `mhc-I_neoepitopes.txt` and `mhc-II_neoepitopes.txt`). The former is an intermediate file that contains the variants and their effects on the protein sequence. It can be used as a reference and provides more information about the variants. The following table describes its content.

| Field         | Value     | Description |
|--------------|-----------|------------|
| chrom | String | The chromosome where the variant is located |
| start | Number | The start position        |





chrom   start   end     gene_id gene_name       transcript_id   source  group   var_type        wt_subsemt_subseq        var_start       aa_var_start    aa_var_end      vaf     ao      dp      TPM     NMD     PTC_dist_ejc     PTC_exon_number NMD_escape_rule






chrom   start   end     allele  gene_id gene_name       transcript_id   source  group   var_type        var_start        wt_epitope_seq  wt_epitope_ic50 wt_epitope_rank mt_epitope_seq  mt_epitope_ic50 mt_epitope_rank  vaf     supporting      TPM     agretopicity    NMD     PTC_dist_ejc    PTC_exon_number NMD_escape_rule















# Neoantigens

