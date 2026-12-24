# ThingsBoard – Product Overview

> Status: DRAFT. Claims marked [V] = verified in a public source (see Evidence Log),
> [I] = my inference.

## 1. What problem does it solve?

ThingsBoard is an IoT platform for device management, data collection,
processing, and visualization. [V – E-01, VERIFY wording]

Underlying problem [I]: organizations with many connected devices need one
common layer to connect devices, store their data, react to events, and show
information to people, without building this infrastructure from scratch for
every project.

## 2. Editions and deployment

| Edition | Notes |
|---------|-------|
| Community Edition (CE) | VERIFY: open-source, self-hosted |
| Professional Edition (PE) | VERIFY: additional enterprise features |
| Cloud | VERIFY: managed service |
| Edge | VERIFY: edge computing component |

This analysis focuses on: [CE / whichever is best documented]. Features available
only in paid editions are tagged "PE" in the feature map. [VERIFY via E-08]

## 3. Stakeholders [I]

| Stakeholder | Interest |
|-------------|----------|
| Platform administrator (sysadmin) | Install, scale, monitor the platform |
| Tenant administrator | Manage devices, dashboards, users of one organization |
| Solution developer / integrator | Connect devices, build rules and dashboards |
| End customer / operator | View dashboards, respond to alarms |
| Device manufacturer | Connect devices via supported protocols |
| Security officer | Authentication, access control, auditability |

## 4. Scope of this analysis

- In scope: [list 8–10 features]
- Out of scope: source-code analysis, performance benchmarking, hands-on production deployment

## 5. Method

Public sources only: official docs, demo videos, API reference, GitHub repository
page, pricing/edition pages. Every claim is in 00-evidence-log.md.

## 6. Known limitations of this analysis

- [Write 3 honest limitations after you finish, e.g., "I did not test scalability claims."]
