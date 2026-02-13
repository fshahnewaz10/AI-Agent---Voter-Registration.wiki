
<img width="700" height="500" alt="Designer" src="https://github.com/user-attachments/assets/23e4575a-bb53-4d0c-a985-0a3aab49e015" />

Project Overview
This project consists of two main components:

Azure Function App - Processes and validates voter registration data
AI Extraction Agent - Uses AI to intelligently extract data from unstructured JSON and interact with users
Key Features
Extracts 5 fields from unstructured JSON:

First Name
Last Name
Date of Birth (DOB)
Address
Status
Registration ID
Handles multiple JSON formats (objects and arrays) Stores validated records in Azure Blob Storage Interactive chat interface via Microsoft Foundry Agent Automatic summarization of batch processing results

AI-Agent---Voter-Registration
An intelligent extraction agent powered by Microsoft Foundry that reads unstructured voter registration JSON data, extracts exactly five fields, and stores them in Azure Blob Storage via an Azure Function.

## Accomplish with this

* Ingest unstructured registration payloads via API (single record or batch) and normalize handling consistently.
* Validate required fields (e.g., name, dob, address, status, registration_id) and immediately return clear errors for missing data—reducing bad writes and manual rework. 
* Store validated records in Azure Storage (Blob) as <registration_id>.json, creating a durable, auditable “system of record” for each registration submission. 
* Use Managed Identity / DefaultAzureCredential to avoid embedding secrets in code (works in Azure with MI; locally with developer auth), making it enterprise-friendly from a security standpoint. 
* Return an actionable response that indicates which records were stored and where (container/blob path), which makes it easy to wire into workflows (Power Automate, Logic Apps, downstream ETL, analytics, etc.)

![1111](https://github.com/user-attachments/assets/396f6aa3-3a04-4caa-ac4c-95a00ab3a421)

* Microsoft Foundry AI Agent → extracts 6 fields from unstructured voter registration JSON: (First Name, Last Name, Date of Birth, Address, Status, Registration ID)
* Azure Function App (HTTP trigger) → validates schema & normalizes fields
* Azure Blob Storage → writes validated JSON records (supports arrays/objects)
_* Optional: batch summary back to the user via the agent; monitoring via Azure Monitor/App Insights._

![eeeee](https://github.com/user-attachments/assets/6a7166c7-c338-4a03-97d5-496f72601324)

Well-Architected Framework (WAF) Design Recommendation: Scalability, Security, Performance Efficiency
* Managed Identity between Function App ⇄ Key Vault
* Prompt/Model Catalog under Azure AI Foundry
* APIM or Event Grid in front of the Function App
* Private endpoints for Azure Key Vault/Storage Account




