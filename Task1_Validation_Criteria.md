| Quality Attribute | Validation Criterion | Expected Result |
|---|---|---|
| Functional Correctness | Verify that an interview can only be published after permission has been recorded. | The system publishes the interview only when permission is granted. |
| Security | Verify that private interviews are excluded from public search results and public access. | Private interviews are not visible or accessible to public users. |
| Functional Correctness | Verify that required interview fields (such as title, interviewee, date, and recording) cannot be submitted empty. | The system rejects incomplete information and displays validation messages. |
| Performance | Measure response time for searching a large collection of interviews. | Search results are returned within the agreed response-time limit (for example, 2 seconds under the test load). |
| Reliability | Run core archive operations repeatedly and check for unexpected failures. | Operations complete without crashes or unexpected errors during the test run. |
| Maintainability | Run automated static analysis and check code quality issues. | The pipeline reports no critical static-analysis issues and meets the configured quality gate. |
| Usability | Verify that validation errors and permission status are clearly shown to administrators. | Administrators receive understandable messages and can identify what action is required. |
