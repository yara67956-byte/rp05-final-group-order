# Group Order Split

## About

A Python system that helps online shoppers create group orders and split delivery costs equally among participants.

## How to use it

1. Open the project in GitHub Codespaces.
2. Install pytest using `python -m pip install pytest`.
3. Run the tests using `python -m pytest -v`.

Group order rules:
- Minimum 2 and maximum 6 people.
- Minimum order total is 100 SAR.
- Delivery costs are shared equally.
- Orders below 100 SAR are placed on hold.

Final test results: 7 passed, 0 failed.

## How to add a change

1. Create a new branch.
2. Make changes, run the tests, and commit.
3. Open a pull request, request a review, and merge after approval.


## Usage Examples

| Number of People | Total Amount | Order Accepted | Order Status |
| --- | --- | --- | --- |
| 2 | 100 SAR | Yes | ready |
| 2 | 99 SAR | No | on_hold |
| 1 | 100 SAR | No | ready |

## Quality Assurance

The project was tested using pytest to verify
the group order rules and boundary conditions.

### Final Test Results

- Total tests: 7
- Passed: 7
- Failed: 0

For detailed test cases and verification results,
see the [QA Test Report](QA_REPORT.md).

## Team

| Name | Role | GitHub username |
| --- | --- | --- |
| Nassab Alahmadi | Product Owner | nassabalahmadi |
| Yara Alradaddi | Software Developer | yara67956-byte |
| Fatimah Almutery | QA Tester | Fatimahl |
| Mayar Albadrani | QA Engineer | maayyaar8-cell |
