# HYBRAIND — Website and Debt Recovery CRM

I designed, built, and deployed HYBRAIND end to end. The platform includes a public website and a role-based CRM for debt recovery teams working across lender portfolios.

## Public website

The website introduces HYBRAIND, explains its collection and communication capabilities, and gives prospective clients a way to explore the platform. I built the site and deployed it on AWS. [Visit hybraind.com](https://hybraind.com/)

## What the CRM can do

| Area | Capabilities |
| --- | --- |
| **Customer data and portfolios** | Import lender spreadsheets, map columns, validate records, and create portfolio views filtered by lender, days past due, balance, or case status. |
| **Collection operations** | Search cases in CM360, assign work to agents, record call outcomes and promises to pay, and track callbacks and follow-ups. Admin, supervisor, and agent workspaces support different responsibilities. |
| **Campaign Centre** | Build and reopen campaigns, review recipients and content, configure schedules and retries, and see saved plans and run status. The platform includes integrations for SMS, RCS, WhatsApp, IVR, agent calling, and voice bots. |
| **Journey Studio** | Build multi-step recovery journeys with delays, branches, eligibility checks, and agent handoffs. Monitor journey progress and cases that need review. |
| **Calling and contact controls** | Manage calling queues and agent assignments. The CRM includes contact-window checks, opt-out controls, and paid-account rechecks on dispatch paths. |
| **Call Audits** | Review call recordings and audit outcomes through a dedicated workspace. |
| **Reporting and dashboards** | Track campaign outcomes and agent activity, filter results by channel or campaign, and generate Excel reports. Dashboards show recovery activity, follow-ups, and operational exceptions. |

## A typical workflow

1. Import a lender's spreadsheet and verify the field mapping.
2. Filter the portfolio into a campaign audience or assign cases to agents.
3. Review recipients, choose approved content, and configure the campaign or journey.
4. Monitor provider results, record dispositions, and review cases that require a follow-up.
5. Filter and export results for operational reporting.

## What I built

My work spans the public website, CRM frontend, backend APIs, database workflows, background workers, provider integrations, and AWS deployment. One performance improvement was separating the Campaign Centre summary from full campaign details, so staff can see saved plans while the larger detail payload is fetched only when they open a campaign.
