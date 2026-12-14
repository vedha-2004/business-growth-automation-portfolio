# Case Study: Founder / Decision-Maker Research

## Business problem
Company prospect lists often lack a clear founder or decision-maker field, making account research slower and less consistent.

## Workflow design
1. Read company identifiers and website fields from a Google Sheets table.
2. Check whether the required founder identifier is available.
3. For records requiring research, issue a search request using a company identifier.
4. Extract candidate founder/profile information from the response.
5. Write the research fields back to the corresponding spreadsheet row.

## Tools represented
n8n, Google Sheets, HTTP Request, external search API.

## Skills demonstrated
Research-process design, conditional logic, batch processing, API response handling and structured spreadsheet updates.

## Quality controls and limitations
Search results can be ambiguous, stale or incorrectly associated with a company. Manually verify every person/profile match before outreach. The workflow export does not establish match accuracy, coverage or time saved. API credentials and source spreadsheet references have been redacted.
