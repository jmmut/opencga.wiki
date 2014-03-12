This section describes the internal architecture of OpenCGA and the main ideas about how it has been implemented. If you want to collaborate with the project, this is the place to start reading! :)

## Data model
We believe that it is important to keep the databases mostly unaware in which format the data was originally stored. A reference to this format will only be stored for specific purposes involving file transfers.

A data model for variants and alignments has been designed and implemented in Java. It explicitly specifies the most commonly used fields, and at the same time provides mechanisms for preserving all the information of a certain format. For a variant, the specified fields would be (among others) chromosome, position, reference and alternatives; if a VCF file is being stored then columns such as INFO are also saved in a key-value data structure.

## Data storage
As many organizations involved in Big Data projects have done, we decided to use technologies such as Hadoop and MongoDB. Relatively small datasets can be stored in a Mongo-only backend, while those expecting a really high load of information could opt for a combination of both technologies, which we decided to name Monbase :)

### Mongo-only backend
This schema uses Mongo for storing all the raw data from the file. The Mongo collection establishes the relationships between variants and sources (typically files). It also stores the most commonly accessed variant statistics for each source. When translated to JSON, the schema would be something similar to the following:

```javascript
{
 "position" : "1:123456",
 "sources" : [ 
    {   
      "sourceId" : "f1",  
      "sourceName" : "file.vcf",
      "ref" : "A",
      "alt" : [ "AT", "TT" ],
      "stats" : {
         "MAF" : 0.05,
         "allele_maf" : "A",
         "missing" : 2,
         "genotype_count" : {
            "0/0" : 12,
            "0/1" : 23,
            "./." : 2
         }
      },
      "samples" : [
            "NA0001" : { "GT" : "0/1", "DP" : 15 },
            "NA0002" : { "GT" : "1/1", "DP" : 12 },
            "NA0002" : { "GT" : "0/1", "DP" : 13 },
      ]
    },
    { "sourceId" : "f2", ...  }
  ]
}
```

Whether to store samples, statistics and variant effects can be configured.

### Monbase (Mongo + HBase) backend
This schema uses HBase for storing raw data and Mongo as an index for the HBase database. 

In HBase, variants are stored in a table with a chr:position in each row. There are 2 column families, one (_data_) for storing the variant and samples information, and another one (_info_) for storing variant statistics in a certain file. 

| Row Key               | Column Family: Data (d)           | Column Family: Info (i)    |
| --------------------- | ----------------------------------| ---------------------------|
| chromosome:position   | columns in the input file         | study statistics           |
| 1:123456              | d:f1_ref = { A }<br/>d:st1_alt = { C }<br/>d:f1_NA001 = { GT : A/C, DP = 5 } | i:f1_stats = { MAF : 0.05, MGF : 0.20, miss : 10 }<br/>i:f1_stats = { MAF : 0.04, MGF : 0.15, miss : 2 } |

Storing pre-calculated statistics allows to retrieve global information for a file very fast. Statistics for a subset of the samples in the file or for combinations of samples from multiple studies must be calculated on demand and won't be stored afterwards; saving all of them would not be affordable.

The Mongo collection establishes the relationships between variants and files. It also stores the most commonly accessed variant statistics for each file. When translated to JSON, the schema would be something similar to the following:

```javascript
{
 "position" : "1:123456",
 "sources" : [ 
    {   
      "sourceId" : "f1",  
      "sourceName" : "file.vcf",
      "ref" : "A",
      "alt" : [ "AT", "TT" ],
      "stats" : {
         "MAF" : 0.05,
         "allele_maf" : "A",
         "missing" : 2,
         "genotype_count" : {
            "0/0" : 12,
            "0/1" : 23,
            "./." : 2
         }
    },
    { "sourceId" : "f2", ...  }
  ]
}
```

## Fault Tolerance
In order to keep memory usage under control, input files are processed and stored in batches of some thousands of variants. Since the process can fail in any batch, a mechanism for fault tolerance and rollback is necessary.

Failures can occur both while inserting raw data in HBase and creating "indexes" in Mongo. When the insertion of a variant fails the system will retry (**note:** there could be an argument for configuring this feature).

If the system can't recover from the failure after several tries, the whole operation must be rollbacked. It is necessary to know which registers have been inserted up to that moment, so an entry must be written to a log file every time a register is successfully stored in the database.