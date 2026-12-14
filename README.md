# E-Commerce Website Manual Testing

A manual QA portfolio project covering core e-commerce workflows: account login, product search, cart management, checkout, and payment.

## Project contents

- docs/test-plan.md: scope, approach, assumptions, and exit criteria.
- test-cases/test-cases.csv: structured positive, negative, and boundary test cases ready for execution.
- defects/defect-report-template.md: Jira-style defect template with reproduction and triage fields.
- defects/defect-log.csv: blank defect tracker for recording verified findings.

## Test status

The test cases are a prepared suite. Execution status is **Not Run** until results are recorded against a specific website, environment, and build. No defects are claimed in this repository; add only issues reproduced during execution.

## Tools

- Jira for defect tracking
- Google Sheets or Excel for importing and updating the CSV trackers

## Suggested workflow

1. Record the target site, environment, build/version, browser, and test date in the test plan.
2. Import test-cases/test-cases.csv into Google Sheets.
3. Execute each case and update its status, actual result, tester, and evidence link.
4. Create a Jira issue for each reproducible defect using the defect template.
5. Keep defects/defect-log.csv synchronized with Jira and record the final retest result.

## Status values

Use Not Run, Pass, Fail, or Blocked for test execution. For defects, use the workflow states configured in your Jira project (for example, Open, In Progress, and Resolved).

## Repository structure

    README.md
    docs/test-plan.md
    test-cases/test-cases.csv
    defects/defect-log.csv
    defects/defect-report-template.md

## License

No license has been selected. Add a LICENSE file before allowing reuse or redistribution.
