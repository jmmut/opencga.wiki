# Catalog Data Models Definition

For more detailed information about the Java data models you can browse the **source code** at [**Java beans**](https://github.com/opencb/opencga/tree/feature/catalog/opencga-catalog/src/main/java/org/opencb/opencga/catalog/beans)

* _id_:
* _attributes_:

## User and Project
This is the root level of the hierarchy. Most relevant attributes are:
* _id_:
* _status_:
* _role_:
* _lastActivity_:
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
      "studies": [],
      "attributes": {}
    }
  ]
}
```

## Study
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

## Job

## Sample


# JSON Schemas