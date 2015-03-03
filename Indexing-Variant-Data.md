### Indexing VCF files
VCF can be indexed executing either using the implemented pipeline in the CLI or using the Java API. Indexing data happens in two consecutive steps: _transformation_ and _load_. During the _transformation_ the VCF data is normalized and converted into an internal variant data model (see [[Data Models]]). During the _load_ this normalized and validated file will be loaded in the active database plugin.


> :construction::construction: This section is **Under construction** :construction::construction:

For this testing area, we are going to use a sample VCF data from the [1000 Genomes Project](http://www.1000genomes.org/). You can use any other file, but all the examples from above uses the VCF file [ALL.chr22.phase1.projectConsensus.genotypes.vcf.gz](ftp://ftp.1000genomes.ebi.ac.uk/vol1/ftp/release/20101123/interim_phase1_release/ALL.chr22.phase1.projectConsensus.genotypes.vcf.gz) 

##### Using the Command Line Interface
OpenCGA provides two ways of indexing VCF data:

1. OpenCGA Analysis: this is a high level CLI that uses OpenCGA Catalog.
2. OpenCGA Storage: this is a low level CLI completely independent of OpenCGA Catalog. You should use this one if you already have a metadata server and only needs a Storage Indexing capabilities.

###### OpenCGA Analysis and Catalog
Work in progess, not ready yet.

###### OpenCGA Storage
:warning: This CLI is a low level CLI. Any metadata record will be done by this application.

[//]: # (This may be the most platform independent comment)

A VCF indexation can be done in one or two steps, depending on if you want to delay the database load or not. It is more illustrative to do the two steps indexation, 

 