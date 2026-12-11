# AI Resume Screening Agent

An AI-powered resume screening and recruitment automation workflow built using **n8n, Groq AI, Gmail, and Google Sheets**.

The system automatically receives job applications through Gmail, extracts candidate information from PDF resumes, evaluates skills against job requirements using AI, detects duplicate applications, and stores screening results in Google Sheets.

---

## Overview

Manual resume screening can be time-consuming, especially when recruiters receive multiple applications.

The **AI Resume Screening Agent** automates the initial resume screening process using AI and workflow automation.

It extracts relevant candidate information, compares technical skills with job requirements, generates structured screening results, and sends email notifications.

The system also handles duplicate resumes, unsupported file formats, and emails without attachments.

## Key Features

- **Automated Email Monitoring:** Detects incoming job application emails using Gmail Trigger.
- **Resume Extraction:** Downloads PDF attachments and extracts their text.
- **AI-Powered Screening:** Uses Groq AI to analyze resumes against predefined job requirements.
- **Skill Matching:** Identifies matched required skills, missing required skills, and matched preferred skills.
- **Candidate Information Extraction:** Extracts candidate name, email, phone number, education, experience, projects, and certifications.
- **Structured AI Output:** Generates structured JSON using an output parser.
- **Duplicate Resume Detection:** Checks candidate email addresses against existing Google Sheets records.
- **Invalid File Detection:** Identifies unsupported attachment formats.
- **Missing Attachment Detection:** Handles application emails without resume attachments.
- **Automated Email Notifications:** Sends screening and duplicate/invalid application notifications.
- **Google Sheets Integration:** Stores candidate screening information for further review.
- **Human Review:** Keeps final recruitment decisions under human control.

## Workflow Architecture

```mermaid
flowchart TD
    A[Gmail Trigger] --> B[Gmail Get Message]
    B --> C{Attachment Exists?}

    C -->|No| D[Missing Attachment Email]
    C -->|Yes| E{PDF Validation}

    E -->|Invalid Format| F[Invalid Format Email]
    E -->|PDF| G[Extract PDF Text]

    G --> H[Edit Fields]
    H --> I[Duplicate Resume Check]
    I --> J{Duplicate?}

    J -->|Yes| K[Duplicate Notification]
    J -->|No| L[Groq AI Resume Screening]

    L --> M[Structured JSON Output]
    M --> N[Google Sheets]
    N --> O[HR Email Notification]
```

## Technologies Used

| Technology | Purpose |
|---|---|
| n8n | Workflow automation |
| Groq AI | AI-powered resume analysis |
| openai/gpt-oss-120b | Language model |
| Gmail | Application email monitoring and notifications |
| Google Sheets | Candidate data storage |
| Structured Output Parser | Structured JSON generation |
| Docker | Local n8n environment |

## How It Works

### 1. Email Monitoring
The Gmail Trigger monitors incoming application emails. Gmail Get Message retrieves the email and its attachments.

### 2. Resume Validation
The workflow checks whether an attachment exists and validates the file extension.

Currently, PDF resumes are supported for text extraction.

### 3. Resume Text Extraction
The Extract From File node extracts text from the uploaded PDF resume.

### 4. AI Resume Analysis
The extracted resume content is sent to the Groq AI model along with the job requirements.

The AI analyzes:
- Required skill matches
- Missing required skills
- Preferred skill matches
- Educational qualifications
- Experience
- Projects and certifications

### 5. Duplicate Detection
The workflow checks whether the candidate's email already exists in Google Sheets.

If a duplicate is found, a notification is sent and the application is not screened again.

### 6. Candidate Data Storage
For new candidates, the structured screening results are stored in Google Sheets.

### 7. Email Notifications
The workflow sends notifications for:
- Newly screened applications
- Duplicate applications
- Unsupported resume formats
- Missing resume attachments

## Candidate Information Extracted

| Field | Description |
|---|---|
| Candidate Name | Applicant's name |
| Candidate Email | Email extracted from resume |
| Phone | Contact number |
| Education | Educational qualifications |
| Experience | Experience in years |
| Technical Skills | Identified technical skills |
| Projects | Project information |
| Certifications | Certifications and training |
| Matched Required Skills | Required skills found in the resume |
| Missing Required Skills | Required skills not evidenced in the resume |
| Matched Preferred Skills | Preferred skills found in the resume |
| Analysis Summary | AI-generated screening summary |
| Manual Review Required | Human verification indicator |

## Project Workflow Results

The workflow has been tested for the following scenarios:

- Successful PDF resume processing
- Candidate information extraction
- AI-based skill matching
- Google Sheets record insertion
- Email notification delivery
- Duplicate candidate detection
- Unsupported attachment detection
- Missing attachment detection

## Getting Started

### Prerequisites

- Docker Desktop
- n8n
- Gmail account
- Google Sheets account
- Groq API key


### Configure Credentials

1. Configure Gmail credentials in n8n.
2. Connect your Google Sheets account.
3. Configure Groq API credentials.
4. Select the `openai/gpt-oss-120b` model.
5. Configure the job requirements and Google Sheets document.

### Import the Workflow

Import the exported n8n workflow JSON into your n8n instance.

Reconnect the required credentials and verify the node configurations before executing the workflow.

## Future Improvements

- DOCX resume extraction support
- Multiple job description management
- Advanced candidate ranking and filtering
- Resume screening analytics dashboard
- Error handling and automatic retry mechanisms
- Cloud deployment
- Recruitment management dashboard

## Responsible AI

This project is designed to assist recruiters with initial resume analysis.

- AI-generated results are recommendations, not final hiring decisions.
- Candidates should not be automatically rejected based on AI output.
- Human verification is required before making recruitment decisions.
- Screening should focus on job-related qualifications and skills.
- Sensitive personal characteristics must not influence candidate evaluation.
