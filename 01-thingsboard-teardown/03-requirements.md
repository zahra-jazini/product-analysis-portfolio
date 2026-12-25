# Requirements (Reverse-Derived from Public Evidence)

Status: DRAFT
Format: EARS syntax. Quality attributes follow ISO/IEC 25010.
Every requirement must have: a source (Evidence ID) and a label (Verified / Inferred).

## Writing rules I follow
1. One requirement = one testable statement.
2. No vague words ("fast", "user-friendly") without a measurable value.
   If the value is unknown, write [TBD] and add it to 08-open-questions.md.
3. A requirement stated in public docs is **Verified**.
   A requirement I deduce from context is **Inferred**.

## EARS patterns
- Ubiquitous: The <system> shall <response>.
- Event: When <trigger>, the <system> shall <response>.
- State: While <state>, the <system> shall <response>.
- Unwanted: If <condition>, then the <system> shall <response>.
- Optional: Where <feature present>, the <system> shall <response>.

## Functional Requirements

| ID | Requirement | Priority | Feature | Source | Label |
|----|-------------|----------|---------|--------|-------|
| FR-01 | The system shall allow a tenant administrator to register a device. | Must | F-01 | E-xx | VERIFY |
| FR-02 | When a device sends telemetry using a supported protocol, the system shall store the data with a timestamp. | Must | F-02, F-03 | E-xx | VERIFY |
| FR-03 | Where device profiles are used, the system shall apply the profile's settings to every device assigned to it. | Should | F-04 | E-xx | VERIFY |
| FR-04 | When a message enters a rule chain, the system shall process it through the chain's nodes in the configured order. | Must | F-05 | E-xx | VERIFY |
| FR-05 | When an alarm condition is met, the system shall create an alarm with a severity level. | Must | F-06 | E-xx | VERIFY |
| FR-06 | The system shall allow a user to acknowledge and clear an alarm. | Should | F-06 | E-xx | VERIFY |
| FR-07 | The system shall allow a user to build a dashboard from widgets. | Must | F-07 | E-xx | VERIFY |
| FR-08 | The system shall separate the data of different tenants. | Must | F-08 | E-xx | VERIFY |
| FR-09 | The system shall restrict user actions according to assigned roles/permissions. | Must | F-09 | E-xx | VERIFY |
| FR-10 | The system shall provide a REST API for managing devices and reading telemetry. | Should | F-10 | E-xx | VERIFY |

Target: 15–20 FRs total. Delete any row you cannot back with evidence.

## Non-Functional Requirements (ISO 25010)

| ID | Quality | Requirement | Measure | Source | Label |
|----|---------|-------------|---------|--------|-------|
| NFR-01 | Security | The system shall authenticate each device before accepting its data. | – | E-xx | VERIFY |
| NFR-02 | Security | The system shall support encrypted communication between devices and platform. | protocol-dependent | E-xx | VERIFY |
| NFR-03 | Reliability | If a device stops sending data, then the system shall be able to show it as inactive. | [TBD] | E-xx | Inferred |
| NFR-04 | Performance efficiency | The system shall handle [TBD] messages per second per node. | [TBD] | E-xx | VERIFY |
| NFR-05 | Compatibility | The system shall support the following protocols: [list from docs]. | – | E-xx | VERIFY |
| NFR-06 | Portability | The system shall be deployable on [list: Docker, Linux, cloud...]. | – | E-xx | VERIFY |
| NFR-07 | Maintainability | The system shall allow rule chains to be changed without restarting the platform. | – | E-xx | VERIFY |
| NFR-08 | Usability | The system shall let a non-programmer build a basic dashboard without code. | – | E-xx | Inferred |
| NFR-09 | Reliability | If the connection to the platform is lost, then the gateway shall buffer data locally and send it after reconnection, preserving timestamps. | Data loss = 0 for outages up to [TBD] | E-13 | Inferred (confirm in gateway docs) |
Cover at least 5 of the 8 ISO 25010 characteristics.

## Business Rules

| ID | Rule | Source | Label |
|----|------|--------|-------|
| BR-01 | A device belongs to exactly one tenant. | E-xx | VERIFY |
| BR-02 | [e.g., a customer user can see only the entities assigned to that customer] | E-xx | VERIFY |
