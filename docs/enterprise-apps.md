# Enterprise application portfolio

The following flow diagrams are explanatory previews, not live organization screenshots.

## HRBOX — HR service platform

```mermaid
flowchart TD
    E["Employee"] --> P["Employee portal"]
    P --> F["Shared foundation"]
    F --> W["Workflow and access"]
    F --> D["Documents and audit"]
    F --> N["Notifications"]
    W --> M["Recruitment / settlement / feedback / profile"]
    F --> G["Controlled AI gateway"]
    M --> H["HR managers"]
```

## Quality complaint management

```mermaid
flowchart LR
    A["Branch submits complaint"] --> B["CRM review"]
    B --> C["Quality control"]
    C --> D["Decision & follow-up"]
    D --> E["Close / audit"]
    E --> F["Management reports"]
```

## Personnel settlement

```mermaid
flowchart LR
    A["Employee exit"] --> B["HR case"]
    B --> C["Unit work queues"]
    C --> D["Review and clearance"]
    D --> E["Final settlement"]
    C --> F["Delay and bottleneck dashboard"]
```

## Other documented applications
- Payroll and payslip self-service: period management, structured Excel imports, HTML/PDF output.
- Employee food ordering: weekly ordering, department scope, satisfaction surveys and reporting.
- AI content workflow: research, content drafting, visual rendering, critic review and human approval.
- E-commerce assistant: catalog-backed conversation and shopping workflow integration.

All examples are intentionally anonymized. No employee records, operational values, credentials or enterprise code are included in this repository.
