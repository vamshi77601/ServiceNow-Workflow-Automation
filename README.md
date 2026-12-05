# ServiceNow-Workflow-Automation
# 🚀 ServiceNow Workflow Automation using Python REST API

## 📌 Project Overview

This project demonstrates ServiceNow workflow automation using Python and REST API integration. It retrieves ServiceNow records programmatically, processes API responses, and provides structured visibility into workflow data.

The objective is to reduce manual interaction with ServiceNow, simplify record retrieval, and establish a foundation for automated IT Service Management (ITSM) operations.

## 🎯 Objectives

- Integrate Python with ServiceNow REST APIs.
- Retrieve records directly from ServiceNow.
- Process JSON responses dynamically.
- Extract workflow information using Python.
- Improve visibility into retrieved ServiceNow records.
- Build a foundation for end-to-end ITSM automation.

## 🏗️ Solution Architecture

```text
       Python Automation Script
                 |
                 v
       ServiceNow REST API
                 |
                 v
        API Authentication
                 |
                 v
       HTTP Request Execution
                 |
                 v
        JSON Response Parsing
                 |
                 v
       Extract Result Records
                 |
                 v
       Data Processing & Logging
                 |
                 v
        Workflow Visibility
```

## 🛠️ Technology Stack

| Component | Technology |
|---|---|
| Programming Language | Python |
| API Integration | REST API |
| HTTP Client | Python Requests |
| Data Format | JSON |
| ITSM Platform | ServiceNow |
| Code Repository | GitHub |

## ⚙️ Implementation

### 1. Import Required Libraries

```python
import requests
import json
```

### 2. Connect to ServiceNow API

Configure the ServiceNow instance API endpoint and authentication.

```python
url = "https://<instance>.service-now.com/api/now/table/<table_name>"

response = requests.get(
    url,
    auth=("username", "password"),
    headers={
        "Accept": "application/json"
    }
)

```

**Security Note:** Use environment variables or a secure secrets manager for credentials instead of hardcoding them.

### 3. Retrieve API Response

```python
if response.status_code == 200:

    data = response.json()

    requests_data = data.get('result', [])

    print("Total Records:", len(requests_data))

else:
    print("API Error:", response.status_code)
    print(response.text)
```

### 4. Display Retrieved Records

For better visibility, format the API response using JSON indentation.

```python
print("\n========== SERVICENOW RECORDS ==========")

print(json.dumps(requests_data, indent=4))
```

### 5. Process Individual Records

```python
for index, item in enumerate(requests_data, start=1):

    print(f"\nRequest Number: {index}")

    print(json.dumps(item, indent=4))
```

This approach allows individual ServiceNow records to be inspected and processed programmatically.

## 📊 Expected Output

```text
========== SERVICENOW RECORDS ==========

Total Records: 3

Request Number: 1
{
    "number": "REQ0010001",
    "short_description": "Sample request",
    "state": "Open"
}
```

*Note: Sample output is illustrative and does not represent actual retrieved records.*

## 🔍 Error Handling

The implementation checks the HTTP response status before processing the JSON payload.

Potential scenarios to handle:

- HTTP 200 – Successful API response.
- HTTP 400 – Invalid request.
- HTTP 401 – Authentication failure.
- HTTP 403 – Insufficient API permissions.
- HTTP 404 – Resource not found.
- HTTP 429 – API rate limit exceeded.
- HTTP 500 – ServiceNow server-side error.

## ▶️ Execution Instructions

### Prerequisites

- Python 3.x
- ServiceNow instance access.
- Valid REST API credentials.
- Appropriate table/API permissions.

### Install Dependencies

```bash
pip install requests
```

### Execute Script

```bash
python snow_automation.py
```

## 🚀 Future Enhancements

- Automated incident and request processing.
- Workflow-based task execution.
- Automated assignment and status updates.
- SLA monitoring and escalation.
- Scheduled automation using Cron or Windows Task Scheduler.
- Integration with monitoring and alerting platforms.
- Automated reporting and dashboard generation.
- Audit logging and execution tracking.

## 💡 Business Value

This project demonstrates how Python-based REST API integration can simplify ServiceNow operations, reduce repetitive manual activities, and establish a scalable foundation for ITSM workflow automation.

## 👨‍💻 Project Focus

**Python | ServiceNow | REST API | JSON | ITSM Automation | Workflow Engineering**
