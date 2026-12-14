# Case Study: Hiring-Signal Research to Outbound Handoff

## Business problem
Hiring activity can provide a timely signal for researching companies that may have a relevant business need. The signal alone does not establish purchase intent.

## Workflow design
1. Retrieve job-posting records from an Apify dataset.
2. Route records according to available poster/company information.
3. Where configured, enrich eligible records with contact information.
4. Use an LLM prompt to draft a short observation about the hiring signal.
5. Prepare eligible records for handoff to an outbound campaign system.

## Tools represented
Make, Apify, Hunter, an LLM integration and Instantly (as configured in the scenario export).

## Skills demonstrated
Workflow orchestration, conditional routing, enrichment logic, prompt design and cross-tool data handoff.

## Quality controls and limitations
A hiring signal is not proof of budget, authority or buying intent. Validate the company, role, contact and personalization before sending outreach. The export does not prove that campaigns were delivered or that replies, meetings or revenue resulted. The available export includes a limited module snapshot; inspect the live scenario for full branch details.
