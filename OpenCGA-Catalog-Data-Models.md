# Catalog Data Models Definition

For more specific information about the Java data models you can browse the **source code** at [**Java beans**](https://github.com/opencb/opencga/tree/feature/catalog/opencga-catalog/src/main/java/org/opencb/opencga/catalog/beans)

## User and Project
        {
          "id": "jcoll",
          "name": "jacobo",
          "email": "em@do.co",
          "password": "dWArAxd6QlNqzL9qGchg",
          "organization": "ACME",
          "role": "USER",
          "status": "",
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
              "diskUsage": 0,
              "acl": [
                {
                  "userId": "*",
                  "read": false,
                  "write": false,
                  "execute": false,
                  "delete": false
                }
              ],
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