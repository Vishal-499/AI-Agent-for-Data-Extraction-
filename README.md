# Data Extraction Workflow

An n8n automation that scans a Google Drive folder, processes PDF and
PNG documents, extracts invoice-related information with AI, and appends
the structured results to Google Sheets.

## Overview

This workflow is designed to reduce manual data entry from invoices and
other business documents. It supports two document-processing paths:

-   **PDF files:** Extracts text from the PDF and passes it to an
    Information Extractor powered by an OpenAI chat model.
-   **PNG files:** Sends the image through an AI Agent powered by Google
    Gemini to extract text, identify the document category, and return
    structured data.

The extracted fields are then written to a Google Sheet. After the
file-processing loop finishes, the workflow sends a completion email
through Gmail.

## Workflow Architecture

``` text
Manual Trigger
      |
      v
Search Google Drive Folder
      |
      v
Download File
      |
      v
Loop Over Items (one file at a time)
      |
      v
Switch: file extension
      |
      +---------------------------+
      |                           |
      v                           v
    PNG                         PDF
      |                           |
      v                           v
AI Agent (Gemini)          Extract Text from PDF
      |                           |
      |                           v
      |                    Information Extractor
      |                    (OpenAI Chat Model)
      |                           |
      +-------------+-------------+
                    |
                    v
           Append Row to Google Sheets
                    |
                    v
             Process Next File
                    |
             Loop completed
                    |
                    v
             Send Gmail Notice
```

## Main Features

-   Searches a configured Google Drive folder for up to **10 files**.
-   Downloads each file and processes files individually using a batch
    size of **1**.
-   Routes files based on their extension:
    -   `.png` → Google Gemini AI Agent
    -   `.pdf` → PDF text extraction and OpenAI Information Extractor
-   Uses structured JSON output for consistent document fields.
-   Appends extracted invoice information to Google Sheets.
-   Sends a Gmail notification after the processing loop completes.

## Extracted Data

The structured extraction example in the workflow includes the following
fields:

  Field                    Description
  ------------------------ --------------------------------------------
  `document_type`          Broad document category, such as Sales
  `document_subtype`       Document subtype, such as Invoice
  `document_date`          Date shown on the document
  `vendor_customer_name`   Vendor or customer name
  `invoice_number`         Invoice identifier
  `amount`                 Amount before tax
  `tax`                    Tax amount
  `total_amount`           Final invoice amount
  `summary`                Short document summary
  `extracted_data`         Additional extracted key-value information

The Google Sheets node maps these values into the following columns:

-   Invoice No.
-   date
-   vendor name
-   Invoice amnt
-   Tax
-   Total Amnt
-   Bill to

## Technology Stack

-   **n8n** --- workflow automation and orchestration
-   **Google Drive** --- source document storage
-   **Google Gemini** --- image/document analysis for PNG files
-   **OpenAI chat model** --- structured extraction from PDF text
-   **Google Sheets** --- destination for extracted records
-   **Gmail** --- workflow completion notification

## Setup

### 1. Import the workflow

1.  Open your n8n instance.
2.  Select **Import from File**.
3.  Choose `Data Extraction Workflow.json`.
4.  Open the imported workflow.

### 2. Configure credentials

Connect your own accounts in the relevant nodes:

-   Google Drive OAuth2 account
-   Google Sheets OAuth2 account
-   Gmail OAuth2 account
-   Google Gemini API credentials
-   OpenAI API credentials

The exported workflow contains credential references from the original
n8n instance. These references are not a substitute for configuring
credentials in your own instance.

### 3. Configure Google Drive

In **Search files and folders**, select the Google Drive folder
containing the documents you want to process.

The current workflow is configured to search **My Drive** and retrieve
up to 10 files from the selected folder. Update the folder selection and
limit as required.

### 4. Configure Google Sheets

In **Append row in sheet1**:

1.  Select your destination spreadsheet.
2.  Select the target worksheet.
3.  Make sure the worksheet has headers matching the mapped column
    names: `Invoice No.`, `date`, `vendor name`, `Invoice amnt`, `Tax`,
    `Total Amnt`, and `Bill to`.
4.  Confirm that the field mappings match your desired output.

### 5. Configure AI nodes

-   The PNG branch uses the Google Gemini Chat Model connected to an AI
    Agent and a Structured Output Parser.
-   The PDF branch uses the OpenAI Chat Model connected to the
    Information Extractor.

Review the model availability and credentials in your n8n environment
before running the workflow.

## How to Run

1.  Place PDF and/or PNG documents in the configured Google Drive
    folder.
2.  Open the workflow in n8n.
3.  Click **Execute workflow**.
4.  Monitor the execution to confirm that each file is downloaded,
    routed, processed, and written to Google Sheets.
5.  Once the loop completes, the Gmail node sends a completion
    notification.

**Current trigger status:** The exported workflow is configured with a
Manual Trigger and is marked inactive. It does not currently run
automatically on a schedule or when a file is added to Drive.

## Repository Contents

``` text
.
├── Data Extraction Workflow.json
└── README.md
```
---
## 🔗 Connect with Me  
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Profile-blue?logo=linkedin)](https://www.linkedin.com/in/vishal-agarwal-74b7341ab/)  


## 💬 Feedback
I’d love to hear your thoughts and suggestions on this project,feel free if you have any question or suggestion regarding this project. 

