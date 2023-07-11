# Config File




In the following the parameters in the `config.yml` are discussed. In principle, the `config.yml` consists of the main blocks data, preproc,...



## data block

The `data` block is the top-level structure that contains the sequencing reads which are specified as the indented blocks `name`, `dnaseq`, and `rnaseq`. 

```
data:
  name: <name/of/sample> 
  dnaseq:
    rep1: <path/to/dnaseq/reads1> [path/to/dnaseq/reads2]
    rep2: <path/to/dnaseq/reads1> [path/to/dnaseq/reads2]
  rnaseq:
    rep1: <path/to/rnaseq/reads1> [path/to/rnaseq/reads2]
```
The `name` key-value pair contains the name of the sample. This is also the name of the folder in which the results of the analysis are stored (e.g., `results/<name/of/sample>`). The blocks `dnaseq` and `rnaseq` specify the paths to the sequencing reads. Here, the key-value pairs 


In the `dnaseq` and `rnaseq` block, the paths to the sequencing reads is specified. 


<path/to/dnaseq/data>` key-value pair the path to the DNA-seq data is defined. This can be either in `.bam` or `.fastq`. In the case of paired-end reads, forward and reverse read need to be separated by space. In a similar manner, `rnaseq: <path/to/rnaseq/data>` defines the RNA-seq data. `Scanneo2` allows to specify multiple samples (replicates), using the same identation within the `dnaseq` or `rnaseq` blocks. It is to be noted that these replicates (Here: `rep1`, `rep2`) can be user defined 





`Scanneo2` achieves best results when both the RNA-seq and DNA-seq is provided, but in principle also works with either DNA-seq or RNA-seq data. However, providing only DNA-seq data is restricted to detecting indels and snvs. 



# Commandline




