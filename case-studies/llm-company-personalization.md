# Case Study: LLM-Assisted Company Personalization

## Business problem
Generic outbound messages are easy to ignore. Research notes can be converted into a concise first-line draft when source context is available.

## Workflow design
1. Read company records and descriptions from Google Sheets.
2. Process records in batches.
3. Use an LLM chain to normalize company names where required.
4. Use a second prompt to generate a short personalization field from company context.
5. Write generated fields back to the spreadsheet.

## Tools represented
n8n, Google Sheets and Groq-hosted LLM nodes.

## Skills demonstrated
Prompt design, data transformation, batch workflow design and spreadsheet integration.

## Quality controls and limitations
LLM-generated claims must be checked against the original company source. Avoid inventing company initiatives or personal facts. Generated copy is a draft, not proof of a buyer relationship, campaign performance or product-market fit.
