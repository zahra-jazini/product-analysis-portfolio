# Requirements Traceability Matrix

Direction: Evidence → Feature → Requirement → Use Case → Process Step → Test Idea
Rule: no requirement without evidence; no use case without requirements.

| Requirement | Evidence | Feature | Use Case | Process step | Test idea |
|-------------|----------|---------|----------|--------------|-----------|
| FR-02 | E-03 | F-03 | UC-01 | E | Send a value; verify it is stored with timestamp |
| FR-05 | E-05 | F-06 | UC-02 | I | Send a value above threshold; verify alarm is created |
| FR-06 | E-05 | F-06 | UC-02 | K | Acknowledge the alarm; verify status changes |
| NFR-01 | E-xx | F-02 | UC-01 | B | Connect with wrong credentials; verify rejection |

## Coverage check
- Requirements without a use case: [list]
- Use cases without requirements: [list]
- Features without requirements: [list]
