# Hidden Requirements and Risks

All items are **Inferred** (my reasoning from the process, technology, and constraints),
not claims about what the product does. Each can be wrong.

| ID | Hidden requirement | Reasoning | Risk if ignored | Related |
|----|--------------------|-----------|-----------------|---------|
| HR-01 | Handle duplicate and out-of-order telemetry | Networks retry; devices resend after reconnect | False alarms, wrong charts | FR-02, FR-04 |
| HR-02 | Device clock vs. server clock policy | Cheap devices have inaccurate clocks | Wrong time series, broken alarm timing | FR-02 |
| HR-03 | Buffering/offline behavior at device or gateway | Industrial sites lose connectivity | Permanent data gaps | UC-01 |
| HR-04 | Data retention and storage growth policy | Telemetry grows continuously | Cost explosion, slow queries | NFR-04 |
| HR-05 | Alarm flapping control (hysteresis/debounce) | Values oscillate around a threshold | Alarm floods, operator fatigue | FR-05 |
| HR-06 | Defined behavior when a device goes offline with an active alarm | Offline ≠ normal | Alarm cleared incorrectly or stuck | UC-02 |
| HR-07 | Audit trail of who changed rules/acknowledged alarms | Industrial accountability | No traceability after incidents | FR-06, FR-09 |
| HR-08 | Credential rotation and revocation for devices | Devices are physically exposed | Compromised device keeps access | NFR-01 |
| HR-09 | Network segmentation (OT/IT) and secure remote access | Industrial networks are sensitive | Attack path into plant network | NFR-02 |
| HR-10 | Safe rollout of device firmware updates (staged, rollback) | A failed update can brick many devices | Mass outage | F-11 |
| HR-11 | Backup/restore and high availability of the platform | Monitoring that is down is blind | Missed critical events | NFR-03 |
| HR-12 | Notification delivery failure handling | Email/SMS can fail | Critical alarm never seen | UC-02 |
## Lesson from industrial practice (HR-03)

In an industrial condition-monitoring project I worked on, the initial assumption
was a continuous internet connection. In practice, connectivity at the plant was
unstable, causing data loss and delayed alarms. This was a hidden requirement that
nobody stated at the start. The resulting requirements were:

- Local buffering/queueing of data at the gateway
- Automatic resend after reconnection
- Connection status visible on the dashboard
- Priority delivery of critical alarms
- Network disconnect/reconnect scenarios added to acceptance criteria and tests

I used this experience to check how ThingsBoard-style platforms handle
