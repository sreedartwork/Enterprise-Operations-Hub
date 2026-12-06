# Enterprise Operations Hub — Volume 2 Case Study

**Project Type:** Microsoft 365 IT Operations and Governance
**Technologies:** SharePoint Online, Power Apps, Power Automate
**Project Status:** Portfolio Demonstration
**Production Status:** Not production-ready

## Published SharePoint Homepage

![Enterprise Operations Hub V2 published homepage](../../screenshots/v2/enterprise-operations-hub-v2-homepage-final.png)

*Published SharePoint homepage showing request submission, request tracking, and the Operations Dashboard.*

## Executive Overview

Enterprise Operations Hub is a Microsoft 365-based IT operations solution designed to demonstrate structured access-request management, workflow automation, SLA tracking, security separation, and operational reporting.

Volume 2 extends the original SharePoint solution with employee request intake, restricted administrator processing, automated approvals, request activity tracking, and a published operations dashboard.

## Business Challenge

IT access-request management requires consistent intake, controlled administrative processing, approval tracking, service-level visibility, and reliable reporting.

Without a coordinated process, requests can be difficult to track, operational responsibilities may be unclear, and administrators may lack visibility into overdue work.

Enterprise Operations Hub demonstrates how Microsoft 365 tools can support these operational requirements.

## Solution Architecture

The solution uses five SharePoint lists:

| SharePoint List | Responsibility |
| --- | --- |
| Access Requests - Employee Intake | Employee-facing request submission |
| Access Requests | Restricted administrator request management |
| Request Activity | Request status-change tracking |
| Request Metrics | Aggregated operational dashboard metrics |
| SLA Policies | Priority-based SLA configuration |

Power Apps provides requester and administrator interfaces.

Power Automate supports intake transfer, approvals, SLA processing, notifications, activity tracking, and dashboard updates.

## Request Processing

Employee submissions are recorded in the employee-facing intake list.

An automated workflow transfers new requests into the restricted administrator list.

The transfer process checks Source Intake Item ID to help prevent duplicate administrator records.

Sequential duplicate-prevention replay testing passed. Simultaneous-request stress testing remains outstanding.

Approval processing and administrator fulfillment are distinct stages. Approval authorizes requested work, while fulfillment records execution.

## Request Lifecycle — Interface and Workflow Evidence

The following sanitized screenshots illustrate the request management interfaces and approval workflow configuration.

### 1. Employee Access Request Submission

![Employee Access Request Form](../../screenshots/04-new-access-request-form.png)

*Power Apps interface for submitting access requests.*

### 2. Employee Request Tracking

![My Requests Interface](../../screenshots/enterprise-operations-hub-my-requests.png)

*Employee-facing interface showing request tracking and completion status.*

### 3. Administrator Fulfillment

![Administrator Fulfillment Interface](../../screenshots/03-admin-view-completed-fulfillment.png)

*Administrator interface showing request status, SLA tracking, and recorded fulfillment information.*

### 4. Automated Approval Workflow

![Power Automate Approval Workflow](../../screenshots/power-automate-approval-workflow.png)

*Power Automate workflow configuration illustrating approval processing and conditional branching.*

These screenshots include development interfaces and demonstration records. They do not independently establish production readiness or actual resource permission grants.

## SLA Management

The solution implements four calendar-elapsed SLA policies:

| Priority | Target |
| --- | --- |
| Critical | 1 hour |
| High | 4 hours |
| Normal | 2 days |
| Low | 5 days |

Documented workflows initialize SLA dates, recalculate relevant changes, detect at-risk and overdue conditions, and record completion outcomes.

## Security and Governance

Employee-facing intake and restricted administrator request management use separate SharePoint permission boundaries.

Documented tests verified that a designated approver could process a Power Automate approval without receiving direct access to the administrator list.

SharePoint denied direct administrator-list access to the designated approver in the tested scenario.

Power Apps interface filtering is not treated as a substitute for SharePoint authorization.

Broader negative-path testing and production security assessment remain outstanding.

## Operations Dashboard

The published SharePoint homepage displays six operational metrics:

- Total Requests
- Pending Approval
- Approved
- In Progress
- Completed
- Overdue

Power Automate updates aggregated values in the Request Metrics list, which are displayed through a SharePoint homepage web part.

A documented dashboard regression test verified that the Approved metric increased from 3 to 4 after a qualifying request change, while unrelated metrics remained unchanged.

The November 14 homepage release also verified navigation to Power Apps, the My Requests screen, and the full Request Metrics list.

## Testing and Validation

The V2 regression matrix records:

- 13 PASS
- 0 PENDING
- 0 FAIL

Documented tests cover selected SLA scenarios, dashboard updates, approval processing, manual fulfillment, activity history, permission separation, and duplicate-processing controls.

These results apply only to the tested scenarios and do not represent exhaustive production validation.

## Known Limitations

- Updated rejection-path validation remains outstanding.
- A fresh combined approval-to-fulfillment regression remains outstanding.
- Simultaneous-request concurrency stress testing is incomplete.
- Broader negative-path security testing is required.
- Actual SharePoint resource permission grants during fulfillment were not independently verified.
- Dynamic approval routing is not implemented in the documented configuration.
- Dashboard reporting has a documented 5,000-item pagination boundary.
- Mobile dashboard presentation requires improvement.
- Production deployment, monitoring, and resilience assessments remain outstanding.

## Professional Skills Demonstrated

- SharePoint Online solution architecture
- SharePoint list design and permissions
- Microsoft 365 governance
- Power Apps application integration
- Power Automate workflow implementation
- SLA management and operational reporting
- Workflow troubleshooting
- Functional regression testing
- Technical documentation and release management

## Future Development

### Volume 2.5 — Power BI Analytics (Planned)

Volume 2.5 will extend the existing operational reporting capabilities through Power BI integration.

Planned capabilities include:

- SharePoint Online data connectivity
- Data modeling and DAX calculations
- Interactive executive KPI dashboard
- Request volume and status analysis
- SLA compliance and overdue request reporting
- Average request completion time
- Historical trends and interactive filters
- SharePoint dashboard integration, subject to licensing and environment requirements

### Volume 3 — Production Hardening

Volume 3 priorities include expanded security testing, dynamic approval routing, concurrency hardening, scalable reporting, monitoring improvements, and deployment automation.

## Supporting Documentation

- [V2 Solution Architecture](../architecture/v2-solution-architecture.md)
- [Dashboard Metrics Architecture](../architecture/dashboard-metrics-architecture.md)
- [V2 Regression Test Matrix](../testing/V2_REGRESSION_TEST_MATRIX.md)
- [V2 Release Notes](../releases/V2_RELEASE_NOTES.md)
- [V3 Roadmap](../roadmap/V3_ROADMAP.md)

## Portfolio Release Status

**V2 portfolio documentation finalized: December 6, 2026.**

This release includes the published SharePoint homepage, sanitized request lifecycle screenshots, documented regression testing results, and the planned V2.5 Power BI analytics roadmap.

This case study documents a portfolio/development demonstration and does not claim production security certification or production readiness.
