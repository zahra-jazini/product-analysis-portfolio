# Use Cases

Status: DRAFT. Fill every step from public docs/demos, then mark VERIFY resolved.

## Actors
- Tenant Administrator
- Solution Developer
- Operator (dashboard user)
- Device (system actor)

---

## UC-01: Connect a Device and Send Telemetry

- **Primary actor:** Solution Developer
- **Secondary actor:** Device
- **Goal:** Data from a physical/simulated device appears in the platform.
- **Preconditions:** Tenant account exists; a protocol supported by the device is available.
- **Main flow:**
  1. The developer creates a device in the platform. [VERIFY]
  2. The platform provides credentials (e.g., access token). [VERIFY]
  3. The device connects using a supported protocol and sends telemetry.
  4. The platform authenticates the device and stores the data.
  5. The developer sees the latest values in the device view.
- **Alternative flows:**
  - A1: Device uses a gateway instead of connecting directly.
- **Exceptions:**
  - E1: Wrong credentials → connection is rejected.
  - E2: Malformed payload → [VERIFY what happens]
- **Postconditions:** Telemetry is stored and visible.
- **Business rules:** BR-01
- **Related requirements:** FR-01, FR-02, NFR-01
- **Evidence:** E-xx

## UC-02: Define an Alarm and Respond to It

- **Primary actor:** Solution Developer (define), Operator (respond)
- **Goal:** People are alerted when a measured value is abnormal.
- **Preconditions:** UC-01 completed.
- **Main flow:**
  1. The developer defines an alarm condition (e.g., temperature above a threshold). [VERIFY where]
  2. A device sends a value exceeding the threshold.
  3. The platform creates an alarm with a severity.
  4. The operator sees the alarm on a dashboard/alarm list.
  5. The operator acknowledges the alarm.
  6. The value returns to normal and the alarm is cleared. [VERIFY]
- **Exceptions:** Device goes offline during an active alarm. [VERIFY]
- **Related requirements:** FR-04, FR-05, FR-06
- **Evidence:** E-xx

## UC-03: Build a Dashboard

- **Primary actor:** Tenant Administrator / Solution Developer
- **Goal:** Operators can monitor devices visually.
- **Main flow:** (fill from the official dashboard tutorial)
- **Related requirements:** FR-07, FR-09, NFR-08
- **Evidence:** E-xx
