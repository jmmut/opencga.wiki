# Catalog Data Models Definition

For more detailed information about the Java data models you can browse the **source code** at [**Java beans**](https://github.com/opencb/opencga/tree/feature/catalog/opencga-catalog/src/main/java/org/opencb/opencga/catalog/beans)

id
attributes

## User and Project
This is the root level of the hierarchy. Most relevant attributes are:
* _id_:
* _status_:
* _role_:
* _lastActivity_:
* _tools_:

Example:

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

## Study

## File

## Job

## Sample


# JSON Schemas