# Project LEVER

**ServiceNow referral coordination and handoff workflow prototype**

Project LEVER explores how a referral-management system can organize an intake request, present candidate receiving facilities, track transport and record handoff activity within a shared ServiceNow application. This is a team software project and a workflow-automation demonstration, not a clinically validated system.

> **Demonstration only.** Do not use this application for patient care, emergency dispatch, facility selection or other real-world healthcare decisions. Use synthetic records only. No live deployment or clinical accuracy is claimed.

## What the project demonstrates

- **Referral intake:** a multi-stage Service Portal widget for entering a referral, reviewing candidate facilities and recording a selection.
- **Scoped records:** a referral table for workflow state, facility references, transport status, summary and handoff fields.
- **Workflow automation:** Business Rules, Script Actions, UI Actions and notifications intended to coordinate state changes across the simulated referral process.
- **AI summarization integration:** asynchronous REST Message calls to configured model providers, an alternate-provider fallback and a mock-summary option.
- **Access-control definitions:** role-based ACLs for the referral table and role-restricted portal/widget configuration.
- **Capacity tracking prototype:** updates to facility bed counts associated with handoff/release actions.

These are source-level capabilities and configuration definitions. Their presence does not establish working integrations, correct authorization, real-time operational data or clinical suitability.

## Technology stack

| Layer | Technology |
| --- | --- |
| Application configuration | ServiceNow SDK 4.6.0, Fluent definitions |
| Server-side logic | JavaScript, GlideRecord, Business Rules, Script Actions |
| Portal interface | Service Portal widget, HTML, SCSS, client JavaScript |
| Data | Scoped referral table and referenced healthcare facility records |
| Integrations | ServiceNow REST Messages; configurable model providers |
| Development | TypeScript, npm, ServiceNow-generated type declarations |

## Architecture

```mermaid
flowchart TD
    A[Portal intake widget] --> B[Scoped referral record]
    B --> C[Business rules and candidate presentation]
    B --> D[Optional model summary request]
    D --> B
    C --> E[Human review in simulated workflow]
    E --> F[State transitions and event actions]
    F --> G[Notifications and handoff record]
    F --> H[Capacity update prototype]
```

## Source map

| Area | Source |
| --- | --- |
| Referral data model | [regional-referral.now.ts](src/fluent/tables/regional-referral.now.ts) |
| Portal interface | [referral-widget.html](src/fluent/portal/referral-widget.html), [referral-widget.client.js](src/fluent/portal/referral-widget.client.js), [referral-widget.server.js](src/fluent/portal/referral-widget.server.js) |
| Access-control definitions | [referral-acls.now.ts](src/fluent/acls/referral-acls.now.ts) |
| Summary engine | [ai-summary-engine.now.ts](src/fluent/business-rules/ai-summary-engine.now.ts) |
| Workflow/event actions | [smart-dispatch.now.ts](src/fluent/flows/smart-dispatch.now.ts), [UI actions](src/fluent/ui-actions/) |
| Notifications | [ems-notifications.now.ts](src/fluent/notifications/ems-notifications.now.ts) |
| SDK settings | [now.config.json](now.config.json), [package.json](package.json) |

## Examine the project locally

This repository contains a scoped ServiceNow SDK application, not a standalone web application that can be opened with Vite or a static server.

With a compatible Node.js/npm environment and access to the SDK dependencies:

```bash
git clone https://github.com/natashakateleonardo/project-lever.git
cd project-lever
npm ci
npm run build
```

The build command invokes the project's pinned ServiceNow SDK. Running a functional demonstration requires a separately configured, authorized ServiceNow development instance, the referenced healthcare tables/roles and facility fields, and instance-specific REST Message/event configuration. Those external resources and credentials are not supplied by this repository. Do not connect this code to an operational system or use real records.

## Limitations and verification

- The referral/facility matching and summary logic are prototypes, not tested or validated clinical decision-support methods.
- The AI integration sends submitted notes to configured external providers and can log response errors. Do not submit private or real patient information.
- The readiness event producer and dispatch handler appear to expect different record identifiers. Their integration requires testing and correction before even a synthetic end-to-end demonstration.
- Record access, input and transition validation, authorization, capacity concurrency, and error handling require further testing. The ACL declarations alone do not prove security.
- No automated test suite is included. This documentation review examined the checked-in source without installing or deploying to a ServiceNow instance, calling model services or exercising healthcare records.

## Contributors

Collaborative project with GitHub contributions from [natashakateleonardo](https://github.com/natashakateleonardo), [valbmg](https://github.com/valbmg), [adamxparx](https://github.com/adamxparx) and [yo-shinxx](https://github.com/yo-shinxx).

Natasha Kate A. Leonardo's linked commits record the initial SDK project structure and subsequent repository/SDK configuration work. The system's portal, automation and integration features are a team achievement; individual module ownership is not inferred from repository ownership.
