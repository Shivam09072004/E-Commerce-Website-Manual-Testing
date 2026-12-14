# Test Plan

## Objective

Validate the primary customer journeys and common failure paths of an e-commerce website through repeatable manual functional testing.

## Scope

- Login and input validation
- Product search and result handling
- Cart additions, quantity changes, and removal
- Checkout form validation and order review
- Payment success and failure handling
- Regression checks for affected workflows after a fix

## Out of scope

Performance, security, accessibility, compatibility certification, and payment-provider certification are not covered by this manual functional suite.

## Preconditions and assumptions

- A test environment and approved test accounts are available.
- Products and inventory are configured for testing.
- Payment testing uses a provider-approved sandbox and test credentials. Never use real cardholder data in this repository.
- Expected behavior must be confirmed against the application requirements; update the cases where the product behaves differently by design.

## Test approach

Run the cases in ../test-cases/test-cases.csv in the target environment. Record actual results, status, tester, date, and evidence link for each execution. For a failure, reproduce it, capture safe evidence, and file a Jira issue with steps, expected and actual results, severity, and priority. Retest fixes and run relevant regression cases.

## Entry criteria

- Target environment is reachable.
- Required accounts and test data are available.
- Requirements or expected behavior are known for the selected flows.

## Exit criteria

- In-scope cases have an execution status and result.
- Every reproducible failure has a linked defect or documented triage decision.
- Fixes under test have been retested and relevant regression coverage recorded.
- Remaining blocked or untested cases are reported with a reason.

## Execution record

Complete this section for each test cycle.

| Field | Value |
|---|---|
| Target site / URL | Not recorded |
| Environment | Not recorded |
| Build / version | Not recorded |
| Browser and version | Not recorded |
| Test cycle / date | Not recorded |
| Tester | Not recorded |
