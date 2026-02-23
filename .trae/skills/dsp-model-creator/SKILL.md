---
name: "dsp-model-creator"
description: "Creates SAP Datasphere models including local tables, views, and other modeling objects. Invoke when user wants to create DSP models or needs guidance on model creation."
---

# SAP Datasphere Model Creator

This skill helps you create various SAP Datasphere models using the `@sap/datasphere-cli` tool, including local tables, views, and other modeling objects.

## Prerequisites

1. **Installed @sap/datasphere-cli**:
   ```bash
   npm install @sap/datasphere-cli
   ```

2. **SAP Datasphere Tenant**:
   - Access to a SAP Datasphere tenant
   - Valid passcode or OAuth credentials

## Usage

### 1. Create Local Table

#### Step 1: Prepare JSON Definition File

Create a JSON file with the following structure:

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

#### Step 2: Execute Create Command

```bash
datasphere objects local-tables create --file-path <definition-file.json> --space <space-name> --host <tenant-url>
```

### 2. Create Other Models

Similar steps apply for creating other modeling objects:

- **Views**:
  ```bash
  datasphere objects views create --file-path <definition-file.json> --space <space-name> --host <tenant-url>
  ```

- **Analytic Models**:
  ```bash
  datasphere objects analytic-models create --file-path <definition-file.json> --space <space-name> --host <tenant-url>
  ```

- **Data Flows**:
  ```bash
  datasphere objects data-flows create --file-path <definition-file.json> --space <space-name> --host <tenant-url>
  ```

## Authentication

### Using Passcode

1. **Get Passcode URL**:
   ```bash
   datasphere config passcode-url --host <tenant-url>
   ```

2. **Access the URL**:
   - Open the returned URL in a browser
   - Log in and copy the passcode

3. **Use Passcode**:
   - The CLI will prompt you for the passcode when executing commands

### Using OAuth

1. **Login**:
   ```bash
   datasphere login --host <tenant-url> --authorization-flow authorization_code
   ```

2. **Provide Credentials**:
   - Client ID
   - Client Secret
   - Authorization URL
   - Token URL

## Examples

### Example 1: Create Local Table

1. **Create definition file** (`local-table.json`):
   ```json
   {
     "definitions": {
       "CUSTOMER_TABLE": {
         "kind": "entity",
         "elements": {
           "CUSTOMER_ID": {
             "@EndUserText.label": "Customer ID",
             "type": "cds.Integer",
             "key": true,
             "notNull": true
           },
           "CUSTOMER_NAME": {
             "@EndUserText.label": "Customer Name",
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
         "@EndUserText.label": "Customer Table"
       }
     }
   }
   ```

2. **Execute command**:
   ```bash
   datasphere objects local-tables create --file-path local-table.json --space SAP_SCT --host https://dwc-field-training.eu10.hcs.cloud.sap
   ```

### Example 2: List Existing Models

```bash
datasphere objects local-tables list --space SAP_SCT --host https://dwc-field-training.eu10.hcs.cloud.sap
```

### Example 3: Read Model Definition

```bash
datasphere objects local-tables read --name CUSTOMER_TABLE --space SAP_SCT --host https://dwc-field-training.eu10.hcs.cloud.sap
```

## Troubleshooting

1. **Passcode Expired**:
   - Get a new passcode from the passcode URL

2. **JSON Format Error**:
   - Validate JSON syntax
   - Ensure proper CDS format is used

3. **Permission Denied**:
   - Check if you have sufficient permissions in the specified space

4. **Model Already Exists**:
   - Use `update` command instead of `create`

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