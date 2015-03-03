### Indexing VCF files
VCF can be indexed executing either using the implemented pipeline in the CLI or using the Java API. Indexing data happens in two consecutive steps: _transformation_ and _load_. During the _transformation_ the VCF data is normalized and converted into an internal variant data model (see [[Data Models]]). During the _load_ this normalized and validated file will be loaded in the active database plugin.

##### Using the Command Line Interface
OpenCGA provides two ways of indexing VCF data:

1. OpenCGA Analysis: this is a high level CLI that uses OpenCGA Catalog.
2. OpenCGA Storage: this is a low level CLI completely independent of OpenCGA Catalog. You should use this one if you already have a metadata server and only needs a Storage Indexing capabilities.

###### OpenCGA Analysis and Catalog
Work in progess, not ready yet.

###### OpenCGA Storage


##### Using Java API
