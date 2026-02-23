# SAP Datasphere CLI Project

This project demonstrates how to use the `@sap/datasphere-cli` tool to create and manage SAP Datasphere models, including local tables, views, and other modeling objects.

## Core Operations Summary

### 1. Installation and Setup
- Initialized a new npm project
- Installed `@sap/datasphere-cli` package version 2026.3.1
- Configured the CLI tool for use with SAP Datasphere tenant

### 2. Authentication
- Used passcode authentication method
- Retrieved temporary authentication codes from the SAP Datasphere authentication endpoint
- Successfully authenticated with the SAP Datasphere tenant

### 3. Model Creation
- Created a local table `TEST_LOCAL_TABLE` in the `SAP_SCT` space
- Created a user information table `USER_INFO_TABLE` in the `SAP_SCT` space
- Both tables were successfully saved and deployed

### 4. Skill Development
- Created a custom skill `dsp-model-creator` for SAP Datasphere model creation
- Documented the skill with detailed instructions and examples
- Merged view creation functionality into the existing skill
- Tested the skill with actual model creation scenarios

## SAP Datasphere Model Creator Skill

### Overview
The `dsp-model-creator` skill provides comprehensive guidance for creating various SAP Datasphere models using the `@sap/datasphere-cli` tool, including local tables, views, and other modeling objects.

### Usage

#### Creating a Local Table
1. **Prepare JSON Definition File**:
   ```json
   {
     "definitions": {
       "TABLE_NAME": {
         "kind": "entity",
         "elements": {
           "COLUMN1": {
             "@EndUserText.label": "Column 1",
             "type": "cds.Integer",
             "key": true,
             "notNull": true
           },
           "COLUMN2": {
             "@EndUserText.label": "Column 2",
             "type": "cds.String",
             "length": 100,
             "notNull": true
           }
         },
         "@EndUserText.label": "Table Label"
       }
     }
   }
   ```

2. **Execute Create Command**:
   ```bash
   datasphere objects local-tables create --file-path <definition-file.json> --space <space-name> --host <tenant-url>
   ```

#### Creating a View
1. **Prepare JSON Definition File**:
   ```json
   {
     "definitions": {
       "VIEW_NAME": {
         "kind": "entity",
         "elements": {
           "COLUMN1": {
             "@EndUserText.label": "Column 1 Label",
             "type": "cds.String",
             "length": 100,
             "notNull": true
           },
           "COLUMN2": {
             "@EndUserText.label": "Column 2 Label",
             "type": "cds.Decimal",
             "precision": 31,
             "scale": 10
           }
         },
         "query": {
           "SELECT": {
             "from": {
               "ref": [
                 "SOURCE_TABLE"
               ],
               "as": "ST"
             },
             "columns": [
               {
                 "ref": [
                   "ST",
                   "SOURCE_COLUMN1"
                 ]
               },
               {
                 "ref": [
                   "ST",
                   "SOURCE_COLUMN2"
                 ]
               }
             ],
             "where": [
               {
                 "ref": [
                   "ST",
                   "SOURCE_COLUMN1"
                 ]
               },
               "=",
               {
                 "val": "some value"
               }
             ]
           }
         },
         "@EndUserText.label": "View Label",
         "@DataWarehouse.businessDefinition.description": "View description",
         "@DataWarehouse.businessDefinition.purpose": "View purpose",
         "@ObjectModel.modelingPattern": {
           "#": "DATA_STRUCTURE"
         },
         "@ObjectModel.supportedCapabilities": [
           {
             "#": "DATA_STRUCTURE"
           }
         ]
       }
     }
   }
   ```

2. **Execute Create Command**:
   ```bash
   datasphere objects views create --file-path <definition-file.json> --space <space-name> --host <tenant-url>
   ```

#### Creating Other Models
*(Note: These model types have not been fully tested. Use with caution.)*

Similar steps apply for creating other modeling objects:
- **Analytic Models**: `datasphere objects analytic-models create --file-path <definition-file.json> --space <space-name> --host <tenant-url>`
- **Data Flows**: `datasphere objects data-flows create --file-path <definition-file.json> --space <space-name> --host <tenant-url>`
- **Replication Flows**: `datasphere objects replication-flows create --file-path <definition-file.json> --space <space-name> --host <tenant-url>`
- **Transformation Flows**: `datasphere objects transformation-flows create --file-path <definition-file.json> --space <space-name> --host <tenant-url>`

### Authentication Methods

#### Using Passcode
1. Get passcode URL: `datasphere config passcode-url --host <tenant-url>`
2. Access the URL in a browser, login, and copy the passcode
3. Provide the passcode when prompted by the CLI

#### Using OAuth
1. Login: `datasphere login --host <tenant-url> --authorization-flow authorization_code`
2. Provide client ID, client secret, authorization URL, and token URL

### Example: Creating a User Information Table

1. **Create definition file** (`user-info-table.json`):
   ```json
   {
     "definitions": {
       "USER_INFO_TABLE": {
         "kind": "entity",
         "elements": {
           "USER_ID": {
             "@EndUserText.label": "User ID",
             "type": "cds.Integer",
             "key": true,
             "notNull": true
           },
           "USER_NAME": {
             "@EndUserText.label": "User Name",
             "type": "cds.String",
             "length": 100,
             "notNull": true
           },
           "EMAIL": {
             "@EndUserText.label": "Email",
             "type": "cds.String",
             "length": 200,
             "notNull": true
           },
           "CREATED_DATE": {
             "@EndUserText.label": "Created Date",
             "type": "cds.Date",
             "notNull": true
           }
         },
         "@EndUserText.label": "User Information Table"
       }
     }
   }
   ```

2. **Execute command**:
   ```bash
   datasphere objects local-tables create --file-path user-info-table.json --space SAP_SCT --host https://dwc-field-training.eu10.hcs.cloud.sap
   ```

3. **Verify creation**:
   ```bash
   datasphere objects local-tables read --name USER_INFO_TABLE --space SAP_SCT --host https://dwc-field-training.eu10.hcs.cloud.sap
   ```

### Example: Creating a Simple View

1. **Create definition file** (`simple-view.json`):
   ```json
   {
     "definitions": {
       "SIMPLE_VIEW": {
         "kind": "entity",
         "elements": {
           "ID": {
             "@EndUserText.label": "ID",
             "type": "cds.Integer",
             "notNull": true
           },
           "NAME": {
             "@EndUserText.label": "Name",
             "type": "cds.String",
             "length": 100
           }
         },
         "query": {
           "SELECT": {
             "from": {
               "ref": [
                 "TEST_LOCAL_TABLE"
               ],
               "as": "T"
             },
             "columns": [
               {
                 "ref": [
                   "T",
                   "ID"
                 ]
               },
               {
                 "ref": [
                   "T",
                   "NAME"
                 ]
               }
             ]
           }
         },
         "@EndUserText.label": "Simple View",
         "@DataWarehouse.businessDefinition.description": "A simple view example",
         "@DataWarehouse.businessDefinition.purpose": "Demonstrate view creation",
         "@ObjectModel.modelingPattern": {
           "#": "DATA_STRUCTURE"
         },
         "@ObjectModel.supportedCapabilities": [
           {
             "#": "DATA_STRUCTURE"
           }
         ]
       }
     }
   }
   ```

2. **Execute command**:
   ```bash
   datasphere objects views create --file-path simple-view.json --space SAP_SCT --host https://dwc-field-training.eu10.hcs.cloud.sap
   ```

## Troubleshooting

### Common Issues
1. **Passcode Expired**:
   - Get a new passcode from the passcode URL

2. **JSON Format Error**:
   - Validate JSON syntax
   - Ensure proper CDS format is used

3. **Permission Denied**:
   - Check if you have sufficient permissions in the specified space

4. **Model Already Exists**:
   - Use `update` command instead of `create`

5. **Invalid Source Table**:
   - Ensure source tables exist in the same space
   - Check table names for typos

### Error Messages
- **"Failed to create an object from a JSON file or input string"**: Check JSON format and table name uniqueness
- **"Invalid request"**: Check authentication credentials and URL format
- **"Permission denied"**: Check space permissions and user roles

## Supported Model Types

- Local Tables
- Remote Tables
- Views
- Analytic Models
- Data Flows
- Replication Flows
- Transformation Flows
- Data Access Controls
- Business Entities
- Fact Models
- Consumption Models
- Intelligent Lookups
- Ontologies
- Contexts
- Types
- Services

## Prerequisites

- Node.js version ^20 || ^21 || ^22 || ^23 || ^24
- npm version ^9 || ^10 || ^11
- Access to a SAP Datasphere tenant
- Valid authentication credentials (passcode or OAuth)

## References

- [SAP Datasphere CLI Documentation](https://help.sap.com/docs/SAP_DATASPHERE/d0ecd6f297ac40249072a44df0549c1a/3f9a42ccde6b4b6aba121e2aab79c36d.html)
- [SAP Datasphere Community](https://pages.community.sap.com/topics/datasphere)
