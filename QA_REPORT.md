QA Test Report
Project: Group Order Split

Tested by: Mayar

Role: QA Engineer

Tested commit: [fd7c40b]
1. Objective
Verify that the group order rules work correctly and confirm that the reported bug has been resolved.
2. Test Coverage
Test Case	Input	Expected Result
TC1	2 people, 100 SAR	Accepted
TC2	2 people, 99 SAR	Rejected
TC3	Order total: 99 SAR	on_hold
TC4	Order total: 100 SAR	ready
3. Test Execution
Testing framework: pytest

Command: python -m pytest -v
4. Test Results
- Total tests: 6
- Passed: 6
- Failed: 0
5. Bug Verification
The order status condition was corrected to use the minimum order amount instead of the minimum number of people.

The reported bug was verified through successful test execution.
6. Conclusion
All six tests passed successfully for the tested commit. The group order rules behave as expected for the executed test cases.

## 7. Additional Test Verification

**Tested by:** Fatimah
**Role:** QA Tester
**Tested commit:** 75791d6

### Objective
Improve test coverage by adding a rejection test.

### Additional Test Case
- Input: 1 person, 100 SAR
- Expected result: Rejected
- Actual result: Rejected

### Test Execution
- Framework: pytest
- Command: python -m pytest -v

### Updated Test Results
- Total tests: 7
- Passed: 7
- Failed: 0

### Conclusion
All seven tests passed, including the additional
single-person rejection test.

