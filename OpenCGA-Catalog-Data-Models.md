# Catalog Data Models Definition

In this section will be explained all the data models used in Catalog. 

For more detailed information about the Java data models you can browse the **source code** at [**Java beans**](https://github.com/opencb/opencga/tree/feature/catalog/opencga-catalog/src/main/java/org/opencb/opencga/catalog/beans) or take a look at the [**JSON Schemas**](#json-schemas).

* [**User**](#user-and-project)
  * Project
    * [**Study**](#study)
      * [**File**](#file)
      * [**Job**](#job)
      * VariableSet
        * Variable
      * [**Sample**](#sample)
        * AnnotationSet
          * Annotation
        * Individual
      * ACL
      * Experiment
      * Dataset
      * Cohort
  * [**Tool**](#tool)
    * Manifest

<!--(
* **[User](#user-and-project)**
  * [Project](#user-and-project)
    * **[Study](#study)**
      * **[File](#file)**
      * **[Job](#job)**
      * [VariableSet](#study)
        * [Variable](#study)
      * **[Sample](#sample)**
        * [AnnotationSet](#sample)
          * [Annotation](#sample)
        * [Individual](#sample)
      * [ACL](#study)**
      * [Experiment](#study)
      * [Dataset](#study)
      * [Cohort](#study)
  * [Tool](#user-and-project)
    * [Manifest](#user-and-project)
)-->

<!--(Plano
* **[User](#user-and-project)**
  * [Tool](#user-and-project)
* **[Study](#study)**
  * [VariableSet](#study)
  * [Experiment](#study)
  * [Dataset](#study)
  * [Cohort](#study)
* **[File](#file)**
* **[Job](#job)**
* **[Sample](#sample)**
  * [Annotations](#sample)
  * [Individual](#sample)
)-->

Some fields can be found in many objects:
* _id_: Numerical identifier unique in the whole Catalog. 
* _attributes_: Any well-formed Json object. Used to storage custom information.
* _lastActivity_: Used to optimize queries. 
[]: # (For a _lastActivity_ known value, if the value matches with the stored, it is not necessary to)  

<!--(Comentario
Comentario
)-->

## User and Project 
This is the root level of the hierarchy. It represents any people registered in the system.

Most relevant fields are:
* _id_: Alphanumerical string identifier. This is the only non-numerical Id. <!--(`^[_A-Za-z0-9-\\+]+$`)-->
* _status_: Accepted account status:
  * _ACTIVE_: 
  * _BANNED_: 
  * _DELETED_: 
  * _ACTIVATION_PENDING_: 
* _role_: Accepted role values:
  * _ADMIN_:
  * _USER_:
  * _ANONYMOUS_:
* _tools_:

Example:
```json
{
  "id": "jcoll",
  "name": "jacobo",
  "email": "em@do.co",
  "password": "dWArAxd6QlNqzL9qGchg",
  "organization": "ACME",
  "role": "USER",
  "status": "ACTIVE",
  "sessions": [
    {
      "id" : "Sq6JKQ5Uv8MOwK5jmgyd",
      "ip" : "10.0.0.14",
      "login" : "20141215162449",
      "logout" : "20141215165837"
    }
  ],
  "lastActivity": "20141215182938676",
  "tools": [],
  "configs": {},
  "attributes": {},
  "projects": [
    {
      "id": 14,
      "name": "Project1",
      "alias": "proj1",
      "creationDate": "20141215182727",
      "description": "Test project",
      "organization": "ACME",
      "status": "",
      "studies": [  ],
      "attributes": {}
    }
  ]
}
```
> \* _In this example the array of studies has been omitted. Will be explained below_

## Study
Main Catalog object. A study is a set of, <!--(inter alia)--> among others, files, jobs and samples. All the elements in a study share **location**, **cypher** and **sharing options** (ACLs).

* _type_:
* _status_:
* _diskUsage_:
* _cipher_:
* _uri_:

```json
{
  "id": 15,
  "name": "Study test 1",
  "alias": "std1",
  "type": "FAMILY",
  "creatorId": "jcoll",
  "creationDate": "20141215182938",
  "description": "",
  "status": "ACTIVE",
  "lastActivity": "20141215182938",
  "diskUsage": 0,
  "cipher": "NONE",
  "acl": [],
  "experiments": [],
  "files": [],
  "jobs": [],
  "samples": [],
  "datasets": [
    {
      "id": 0,
      "name": "bam_test_files",
      "creationDate": "20141215182938",
      "description": " ... ",
      "files": [ 26, 27, 28, 29, 35, 36, 38],
      "attributes": {}
    }
  ],
  "variableSets": [],
  "uri": "hdfs:///data/opencga/catalog2/users/jcoll/projects/14/15/",
  "stats": {},
  "attributes": {}
}
```
## File
```json
{
  "id" : 3,
  "name" : "chr14.phase1_release_v3.20101123.snps_indels_svs.genotypes.refpanel.AMR.vcf.gz",
  "type" : "FILE",
  "format" : "GZIP",
  "bioformat" : "VARIANT",
  "path" : "data/vcf/chr14.phase1_release_v3.20101123.snps_indels_svs.genotypes.refpanel.AMR.vcf.gz",
  "ownerId" : "jcoll",
  "creationDate" : "20141215162449",
  "description" : " ... ",
  "status" : "READY",
  "diskUsage" : 24276833,
  "experimentId" : -1,
  "sampleIds" : [ ],
  "jobId" : -1,
  "acl" : [ ],
  "stats" : { },
  "attributes" : { }
}
```
## Job

```json

{
  "id" : 138,
  "name" : "Test job",
  "userId" : "jcoll",
  "toolName" : "network-miner",
  "date" : "20141031151537",
  "description" : " ... ",
  "startTime" : 1415632245213,
  "endTime" : 1415632258708,
  "outputError" : "",
  "commandLine" : "/opt/opencga/analysis/network-miner/babelomics/babelomics.sh --tool network-miner  --seedlist 150140.chrom20.ILLUMINA.bwa.CHM1.20131218.bam.bai --significant-value 0.05 --list HG00096.mapped.ILLUMINA.bwa.GBR.low_coverage.20120522.bam --list-tags gene --intermediate 1 --outdir /home/cafetero/opencga/catalog/jobs/J_KrOrWfEwkx/ --order ascending --interactome hsa --randoms 500 --components false --group all --o-name result",
  "visits" : -1,
  "status" : "READY",
  "outDirId" : "6",
  "tmpOutDirUri" : "file:///home/cafetero/opencga/catalog/jobs/J_KrOrWfEwkx/",
  "input" : [
    66
  ],
  "tags" : [ ],
  "output" : [
    658,
    659
  ],
  "attributes" : { },
  "executionAttributes" : {
    "type" : "analysis",
    "jobExecutionId" : "268",
    "executionManager" : "SGE",
    "qname" : "normal.q",
    "group" : "cafetero",
    "jobname" : "network-miner_Test_job",
    "end_time" : "Wed Dec 10 11:10:06 2014",
    "jobnumber" : 268,
    "failed" : 0,
    "start_time" : "Wed Dec 10 11:10:06 2014",
    "hostname" : "host001",
    "qsub_time" : "Wed Dec 10 11:10:00 2014",
    "mem" : "0.000",
    "cpu" : "0.049",
    "exit_status" : 0
  }
}
```
## Sample

```json
{
  "id" : 19,
  "name" : "SMP00096",
  "source" : "",
  "individual" : null,
  "description" : " ... ",
  "annotationSets" : [
    {
      "name" : "Basic annotation",
      "variableSetId" : 21,
      "annotations" : [
        { "id" : "NAME",      "value" : "Glennie the platypus" },
        { "id" : "BORN-DATE", "value" : "20071000000000" },
        { "id" : "GENDER",    "value" : "FEMALE" }
        { "id" : "PHEN",      "value" : "CASE" }
        { "id" : "WEIGHT",    "value" : 25.38 }
      ],
      "date" : "20141216135957",
      "attributes" : { }
    }
  ]
}

```


# JSON Schemas