# HR Agencies Workflow

## Overview

This automation **scrapes HR and recruitment job postings from LinkedIn and Indeed, finds the hiring companies' domains using AI, enriches contacts through Apollo with bulk enrichment, verifies emails via Reoon, saves leads to Google Sheets, and pushes qualified contacts to both Aimfox (LinkedIn) and Instantly (email) campaigns**. It targets HR managers, directors, and C-suite at companies that are actively hiring.

## How It Works

```
Form (Job Title + Location) -> Scrape LinkedIn + Indeed -> AI Domain Lookup -> Apollo Org Enrich -> Find HR People -> Bulk Enrich -> Email Verify -> Google Sheets -> Aimfox + Instantly
```

### Workflow Diagram

```mermaid
flowchart TD
    A["Form Input\nJob title, location, count"] --> B["LinkedIn + Indeed Scrape"]
    B --> C["AI Agent + Tavily\nFind company domains"]
    C --> D["Apollo Org Enrichment"]
    D --> E["Apollo People Search\nHR managers + directors"]
    E --> F["Bulk Enrich\nBatches of 10"]
    F --> G["Reoon Bulk Email Verify"]
    G --> H["Google Sheets\nLead database"]
    H --> I["Aimfox + Instantly\nOutreach campaigns"]

    style A fill:#1B3A4B,color:#fff
    style C fill:#3D5A80,color:#fff
    style E fill:#2C5F7C,color:#fff
    style G fill:#4A6D7C,color:#fff
    style H fill:#1B3A4B,color:#fff
    style I fill:#274C36,color:#fff
```

## Integrations

- **Apify** - LinkedIn and Indeed job scraping
- **OpenAI (GPT-4.1-mini)** - Company domain discovery
- **Tavily** - Web search
- **Apollo.io** - Organization enrichment, people search, and bulk enrichment
- **Reoon** - Bulk email verification
- **Google Sheets** - Lead database
- **Aimfox** - LinkedIn outreach
- **Instantly** - Email outreach

## Setup

1. Import `HR_agencies_workflow.json` into your n8n instance.
2. Update all credentials.
3. Update Aimfox campaign ID and Instantly campaign ID.
4. Activate the workflow and submit a job search through the form.
