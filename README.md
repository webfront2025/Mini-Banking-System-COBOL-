# Mini Banking System (COBOL)

A robust backend banking engine developed in COBOL, simulating core banking operations including transaction processing, financial auditing, and Anti-Money Laundering (AML) checks.

##  Key Features

- **Transaction Processing:** Handles file-based data processing with fixed-field positions.
- **Financial Reporting:** Generates detailed account statements with balance calculations and currency conversion (USD/EUR to DKK).
- **Statistics Module:** Analyzes top customers, monthly transaction volumes, and branch-specific (store) performance.
- **AML Logic (Anti-Money Laundering):** 
    - Automated screening of customers against global sanction lists.
    - Implemented **Weighted Match Logic** based on Name, Aliases, Date of Birth, and Country of Origin.
- **Reporting Engine:** Outputs automated account statements, statistical summaries, and compliance/sanction reports.

##  Tech Stack
- **Language:** COBOL
- **Concepts:** File Handling (Sequential/Indexed), Data Validation, Financial Mathematics, Compliance Logic.