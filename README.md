# Business Growth & Automation Portfolio

A practical portfolio of business-development workflow experiments and independent audience-building work. The projects cover prospect research, hiring-signal research, lead enrichment, outbound-message personalization, and content-led growth.

**Owner:** Vedha Reddy Yalluru  
**Focus:** Business development · Growth operations · AI-assisted workflow automation · Content strategy

> These projects document workflow configuration, experimentation and early-stage audience development. They are not proof of production deployment, successful delivery, paying customers, meetings booked, conversion rates or revenue. Any outcomes should be added only when supported by verifiable evidence.

## What this portfolio demonstrates

- Translating manual prospecting and sales-research steps into repeatable workflows.
- Organizing company and contact information in spreadsheet-based pipelines.
- Applying conditional routing, batch processing and data transformation.
- Using LLM prompts to draft research summaries and outreach personalization.
- Connecting research, enrichment and outbound tools across workflow steps.
- Defining a niche audience and developing practical newsletter content for it.
- Applying copywriting, publishing and community-engagement practices to an early-stage creator project.

## Featured projects

### 1. AI Solopreneur Filter — Substack newsletter
**Publication:** [AI Solopreneur Filter](https://theaisolopreneurr.substack.com/)  
An independent newsletter focused on practical AI workflows for solopreneurs, freelancers and indie hackers. The project covers audience positioning, editorial planning, copywriting, newsletter publishing and engagement through Substack Notes, comments and restacks. It had **30+ subscribers as of December 3, 2026**.

See the [Substack case study](case-studies/ai-solopreneur-filter-substack.md) for the project scope, work undertaken and evidence limitations. Subscriber count is an early audience signal; no paid conversions or revenue are claimed.

### 2. LinkedIn hiring-signal research to outbound handoff — Make
**Workflow:** [make-linkedin-hiring-signal-to-outbound.json](workflows/make/make-linkedin-hiring-signal-to-outbound.json)  
Uses an Apify dataset as an input and includes routing logic for processing hiring-related records. The scenario export is a configuration snapshot; inspect the Make canvas and connected modules before attempting to run it.

### 3. Founder / decision-maker research — n8n
**Workflow:** [n8n-founder-decision-maker-research.json](workflows/n8n/n8n-founder-decision-maker-research.json)  
Reads company records, branches based on available identifiers, makes an external search request and writes extracted research fields back to a spreadsheet. Search matches require manual verification.

### 4. Company-name normalization and personalization — n8n
**Workflow:** [n8n-company-name-normalization-and-personalization.json](workflows/n8n/n8n-company-name-normalization-and-personalization.json)  
Processes company records in batches, uses LLM chains for company-name cleanup and personalization, and maps generated fields back to a spreadsheet.

### 5. Demand-side personalization — n8n
**Workflow:** [n8n-demand-side-personalization.json](workflows/n8n/n8n-demand-side-personalization.json)  
Uses company/contact context to draft a demand-side personalization field and update a corresponding spreadsheet row.

### 6. Recruiting-partner personalization — n8n
**Workflow:** [n8n-recruiting-partner-personalization.json](workflows/n8n/n8n-recruiting-partner-personalization.json)  
A related workflow variant for generating recruiting-partner-oriented personalization from company context.

## Tools represented

- **Automation:** Make, n8n
- **Research and data:** Apify, Google Sheets, HTTP search APIs
- **Enrichment and outbound:** Hunter, Instantly (where configured in the exported scenario)
- **AI / LLM:** Groq-hosted models and other LLM integrations represented in the exports
- **Publishing:** Substack
- **Format:** JSON workflow exports and Markdown documentation

## Repository structure

```text
workflows/
  make/   # Make scenario export
  n8n/    # n8n workflow exports
case-studies/
  # Process-level explanations and limitations
screenshots/
  # Add redacted workflow-canvas screenshots here
```

## Security and reuse

- Credentials, tokens, personal contact data, account identifiers and source spreadsheet IDs have been redacted where identified.
- The exported workflows are **not plug-and-play**. Recreate credentials in your own Make/n8n instance and replace redacted resource references with your own test resources.
- Review every node/module, prompt, URL, mapping and permission before execution.
- Use synthetic or consented test records. Do not upload private prospect lists or customer data.
- Keep secrets in the platform's credential manager or environment variables; never commit them to Git.
- The founder-research workflow uses an external search API placeholder. Add your own credential securely inside n8n.

## Evidence to add next

1. Redacted screenshots of each workflow canvas.
2. A short screen recording or GIF showing a test run with synthetic data.
3. A small before/after example with fake company/contact records.
4. Verified process metrics, newsletter engagement metrics or product results, with measurement period and sample size.

## About

This repository documents hands-on experimentation in sales research, lead generation, AI-enabled business operations and content-led audience development. It is intended as a learning and professional portfolio; descriptions distinguish project activity and early signals from verified business outcomes.
