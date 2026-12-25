# BankDesk360 | Salesforce Financial Services Cloud

**Independent team project** · Fictional banking proof of concept · Portfolio case study

BankDesk360 explores a connected customer journey for a fictional bank: account application, identity-verification workflow, risk assessment, review and approval, customer onboarding, digital banking servicing, and agent-assisted support.

## My contributions — Keerthana Ananthanarayanan

**Role: Salesforce Developer & Business Analyst**

- Developed the customer onboarding application form and supported its application-to-approval workflow.
- Developed and configured approval process functionality for customer onboarding, including risk-based routing and review.
- Translated business requirements into Salesforce functionality and helped validate the onboarding process.
- Collaborated with the team on automation and integration requirements.

## Solution overview

| Module | High-level scope |
|---|---|
| Customer onboarding | Application intake, validation and status tracking |
| Compliance and approval | KYC concept, risk classification and human approval |
| Customer setup | Customer and financial-account record lifecycle |
| Digital servicing | Experience Cloud portal and service-request management |
| Automation | Flow, Apex, approvals, notifications and reports |
| AI and collaboration | Agentforce concept and Slack integration |

## Technology

Salesforce Financial Services Cloud • Experience Cloud • Flow • Apex • Approval Processes • Agentforce • Slack • SOQL

## Architecture

```mermaid
flowchart LR
    A[Customer application] --> B[Validation and KYC]
    B --> C[Risk assessment]
    C --> D[Human review and approval]
    D --> E[Customer onboarding]
    E --> F[Experience Cloud servicing]
    F --> G[Service cases]
    G --> H[Reporting and collaboration]
```

[View the conceptual architecture and scope](docs/architecture.md) · [Contributions and project provenance](docs/provenance.md)

## Privacy and attribution

This public repository is a documentation-only case study, not a deployable banking application. The original team code, metadata, screenshots, configuration, data and inherited history are not included. It does not perform identity checks, collect personal information, connect to a bank, or move funds.

BankDesk360 is a team-built proof of concept, not a real banking implementation or a solo project. The original MIT license and copyright notice are retained in [LICENSE](LICENSE).
