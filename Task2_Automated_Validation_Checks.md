| Quality Attribute | Automated Validation Check | Expected Result | Actual Result (Sample) | Pass/Fail |
|---|---|---|---|---|
| Functional Correctness | Automated test attempts to publish an interview without recorded permission. | Publishing is blocked. | Publishing was blocked. | Pass |
| Security | Automated search/access test checks whether a private interview appears to a public user. | Private interview is not returned or accessible. | Private interview was not returned or accessible. | Pass |
| Functional Correctness | Submit an interview record with required fields missing. | Submission is rejected with validation errors. | Submission was rejected and errors were displayed. | Pass |
| Performance | Load test searches a large interview dataset and measures response time. | Search completes within 2 seconds under the defined test load. | Search completed in 1.6 seconds. | Pass |
| Reliability | Automated test suite repeatedly performs upload, save, search, and retrieval operations. | No unexpected errors or crashes occur. | No unexpected errors occurred in the test run. | Pass |
| Maintainability | CI runs static analysis and checks the configured quality gate. | No critical issues; quality gate passes. | No critical issues reported. | Pass |
| Usability | UI test checks whether required-field errors and permission status messages are displayed. | Clear, actionable messages are displayed. | Messages were displayed as expected. | Pass |
