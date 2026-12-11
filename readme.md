# Customer Enquiry Automation Using n8n

An automated customer enquiry management system built with **n8n**, **Google Sheets**, and **Gmail**.

## Project Overview

This project automates the process of receiving, processing, and managing customer enquiries.

The workflow captures customer information, processes and structures the submitted data, stores enquiry records in Google Sheets, and supports automated email communication through Gmail.

The goal is to reduce manual data entry, improve enquiry tracking, and streamline customer communication.

## Workflow Architecture

![Customer Enquiry Workflow](screenshots/workflow.png)

## Technologies Used

| Technology | Purpose |
|---|---|
| n8n | Workflow automation and orchestration |
| Google Sheets | Customer enquiry storage |
| Gmail | Email communication |
| Google OAuth2 | Secure Google service authentication |
| Docker | Local n8n hosting |

## Key Features

- Automated customer enquiry processing.
- Customer information extraction.
- Data cleaning and field mapping.
- Automatic enquiry record storage in Google Sheets.
- Gmail integration for email communication.
- Enquiry status tracking.
- Locally hosted automation using Docker.

## Workflow Process

1. **Receive Enquiry:** Capture submitted customer information.
2. **Process Data:** Extract and structure the enquiry details.
3. **Edit Fields:** Organize the data into the required fields.
4. **Google Sheets:** Append the enquiry to the spreadsheet.
5. **Gmail:** Support automated customer email communication.

## Project Structure

```text
n8n-customer-enquiry-automation/
│
├── workflows/
│   └── customer-enquiry-automation.json
│
├── screenshots/
│   └── workflow.png
│
├── README.md
└── .gitignore
```

## Getting Started

### Prerequisites

- Docker Desktop
- n8n
- Google account
- Google Cloud Console project

### Installation and Setup

**1. Run n8n**

Start your local n8n instance using Docker.

**2. Clone the repository**

```bash
git clone https://github.com/YOUR-USERNAME/n8n-customer-enquiry-automation.git
```

**3. Open the project**

```bash
cd n8n-customer-enquiry-automation
```

**4. Import the workflow**

- Open your local n8n instance.
- Create a new workflow.
- Import `workflows/customer-enquiry-automation.json`.

**5. Configure Google integrations**

- Set up Google Sheets OAuth2 credentials.
- Set up Gmail OAuth2 credentials.
- Authorize your Google account.
- Select the appropriate Google spreadsheet.

**6. Test the workflow**

Execute the workflow and verify that customer enquiries are correctly processed and stored.

## Security

- No OAuth client secrets or passwords are included in this repository.
- Credentials should be configured directly inside n8n.
- Avoid committing `.env` files, API keys, access tokens, or sensitive customer information.
- Review exported workflow JSON files before publishing them.

## Future Improvements

- Automated acknowledgement emails.
- Customer enquiry notifications.
- Duplicate enquiry detection.
- Improved error handling and logging.
- Customer enquiry reporting dashboard.

## Author

**Joel Kioko**

Data Analytics | Data Science | AI & Automation

GitHub: [JoelKy-coder](https://github.com/JoelKy-coder)

---

*Built as a practical workflow automation project using n8n and Google integrations.*
