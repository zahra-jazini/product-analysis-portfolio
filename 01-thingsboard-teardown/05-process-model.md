# Process Model: From Telemetry to Resolved Alarm

Status: DRAFT (flow based on public docs; verify each step)

```mermaid
flowchart LR
    A[Device sends telemetry] --> B[Platform authenticates device]
    B --> C{Authenticated?}
    C -- No --> D[Reject and log]
    C -- Yes --> E[Store telemetry]
    E --> F[Rule chain processes message]
    F --> G{Condition met?}
    G -- No --> H[Dashboard updated]
    G -- Yes --> I[Create alarm]
    I --> J[Notify operator]
    J --> K[Operator acknowledges]
    K --> L[Condition clears]
    L --> M[Alarm cleared]
```

## Steps and related requirements
| Step | Description | Requirement |
|------|-------------|-------------|
| B | Authentication | NFR-01 |
| E | Storage | FR-02 |
| F | Rule processing | FR-04 |
| I | Alarm creation | FR-05 |
| K | Acknowledge | FR-06 |

## Where the process can fail (feeds 07-hidden-requirements)
- Duplicate or out-of-order messages
- Device offline while alarm is active
- Notification delivery fails
- Rule chain error
