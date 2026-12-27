# Applied AI — selected architecture and use cases

This page shows illustrative workflows based on documented project capabilities. The diagrams are not production screenshots and contain no operational data.

## Agentic BI: ask a data question
```mermaid
flowchart TD
    Q["Authorized business question"] --> R["Agent router"]
    R --> S["SSAS agent / DAX"]
    R --> T["SQL agent / read-only"]
    R --> U["BI developer / dashboard agent"]
    S --> V["Semantic model"]
    T --> W["Structural query guard"]
    W --> X["Approved data source"]
    V --> Y["Result validation and chart"]
    X --> Y
    U --> Y
    Y --> Z["Explain result and assumptions"]
```
**Example:** a sales manager asks which product group has the lowest target achievement. The agent routes the request and produces a result based on authorized measures. Query validation, role enforcement and result verification remain separate from LLM output.

## Enterprise knowledge and commission assistant
```mermaid
flowchart LR
    P["Authorized PDF / Word"] --> A["Parse / chunk / embed"]
    A --> V["PostgreSQL / pgvector"]
    Q["User question"] --> R["Retrieval / reranking"]
    V --> R
    R --> L["LLM provider"]
    L --> C["Answer with supporting content"]
    C --> H["Human verification for decisions"]
```
**Example:** a sales supervisor asks how a commission rule applies for a particular sales channel. A specialized pipeline retrieves the relevant policy and supports calculation; the final operational decision requires validating the rule and inputs.

## AI Gateway and provider management
```mermaid
flowchart LR
    App["Enterprise apps"] --> Gate["AI Gateway"]
    Gate --> Policy["Permissions / quotas / usage logs"]
    Policy --> Local["Local provider: Ollama"]
    Policy --> Cloud["Approved cloud provider"]
    Policy --> Mock["Test provider"]
```
**Deployment considerations:** least privilege; environment-injected secrets; HTTPS; approval for external data transfer; cost limits; audit and evaluation; controlled rollback. Local or cloud models are chosen according to data sensitivity, latency, quality and infrastructure.

## Public demonstration

[Nexus customer-risk analytics](https://github.com/khanfini/Nexus) — synthetic SQL and an interactive dashboard. Existing enterprise source code is not published here.
