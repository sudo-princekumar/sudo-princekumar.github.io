---
title: "From CI/CD to Agentic Delivery: Managing a Cloud Pipeline with Microsoft Foundry"
---

# From CI/CD to Agentic Delivery: Managing a Cloud Pipeline with Microsoft Foundry

**December 2026 · Prince Kumar · Agentic DevOps / Azure Engineering**

Modern CI/CD pipelines are excellent at repeatable execution. They are less effective when an engineer must interpret ambiguous failures, correlate evidence across systems, understand the impact of an infrastructure change and coordinate the right next action.

Agentic AI can help with that reasoning and coordination layer. The important design principle is to let agents *interpret and recommend*, while established pipeline stages, policy engines and authorised people continue to control high-impact actions.

This article presents an illustrative enterprise reference architecture using GitLab CI/CD, Microsoft Foundry Agent Service, Terraform, Azure services and ServiceNow. It is a solution pattern and learning exercise—not a claim that this exact design has been deployed for a named customer.

## 1. The scenario

A platform team manages Azure infrastructure for multiple applications and environments. Teams submit Terraform changes through GitLab. A typical delivery includes:

- Terraform formatting, validation and plan generation.
- Security and policy checks for identity, network exposure, encryption and tags.
- A review of the plan and any destructive or high-risk changes.
- A change record and approval for production.
- Controlled deployment followed by health checks and operational handover.

The challenge is not simply running these steps. It is making sense of failures and context: Which module changed? Is the error transient? Does the plan expose a public endpoint? Is the change inside an approved window? Did the latest deployment cause a new alert?

A Foundry-based agent layer can help assemble this context and route work to specialist tools.

## 2. Reference architecture

`Developer → GitLab merge request → CI pipeline → Foundry orchestrator → specialist agents/tools → approval gate → Terraform apply → Azure Monitor`

**Core components**

1. **GitLab CI/CD** — remains the source of truth for code review, pipeline stages, artifacts and execution status.
2. **Microsoft Foundry Agent Service** — hosts prompt or code-based agents, manages conversations and tool calls, and provides a managed endpoint.
3. **Orchestrator agent** — interprets the event and coordinates specialist agents in a defined workflow.
4. **Specialist agents** — focus on pipeline diagnostics, IaC review, security controls and operations.
5. **Enterprise tools** — expose approved functions or MCP tools for GitLab, Terraform plan artifacts, Azure Resource Graph, Azure Policy, Key Vault metadata, ServiceNow and Azure Monitor.
6. **Human approval** — an authorised engineer or change approver decides whether production execution can proceed.

Foundry supports prompt agents and hosted agents, tool calling, MCP-based toolboxes, identity controls and observability. See the [Microsoft Foundry Agent Service overview](https://learn.microsoft.com/en-us/azure/foundry/agents/overview).

## 3. How the pipeline works

### Step 1 — Start with a trusted event

A GitLab webhook or pipeline event sends a minimal payload: repository, commit, merge request, environment and pipeline identifier. The integration authenticates the caller and validates the event signature. Avoid sending secrets or unnecessary source data into the prompt.

### Step 2 — Let the orchestrator plan the work

The orchestrator retrieves approved metadata and chooses a workflow:

- For a failed validation stage, ask the pipeline diagnostic agent to inspect logs.
- For a Terraform plan, ask the IaC review agent to summarise resource changes and flag risk.
- For a security finding, ask the security agent to map the finding to the relevant policy and remediation guidance.
- For a post-deployment alert, ask the operations agent to correlate telemetry with the release.

A predictable workflow can use sequential steps and explicit branching. Keep the workflow definition version-controlled and review changes like application code.

### Step 3 — Use specialist agents with narrow tools

**Pipeline diagnostic agent:** reads a bounded set of job logs and known runbooks, classifies the failure, explains likely causes and proposes a remediation. It may create a draft issue or request an approved rerun; it should not rewrite protected branches.

**IaC review agent:** reads the Terraform plan JSON and metadata, identifies additions, changes and deletions, highlights destructive or externally exposed resources, and explains policy findings. The Terraform CLI and policy engine—not the language model—remain authoritative for validation.

**Security agent:** checks approved control evidence such as RBAC scope, private connectivity, encryption, diagnostic settings, secret references and network rules. It reports evidence and gaps rather than declaring a workload compliant based on a conversational answer.

**Operations agent:** correlates deployment metadata with Azure Monitor alerts, logs and service health. It prepares an incident summary and links the evidence to ServiceNow.

### Step 4 — Keep execution deterministic

The agent can recommend a plan, but the pipeline owns the actual command execution. A safe production sequence looks like this:

1. Generate and store the Terraform plan artifact.
2. Run automated policy and security checks.
3. Ask the agent to explain the plan and findings.
4. Require review by the relevant engineer and change approver.
5. Revalidate the exact plan and commit before apply.
6. Execute through a protected runner with a least-privilege identity.
7. Verify service health and record the outcome.

Do not let a model construct arbitrary shell commands and execute them with production credentials. Expose small, typed, allow-listed tools instead.

## 4. What changes across industries?

The same architecture can be adapted to different operating environments. These are illustrative patterns, not claims of customer deployments.

### Telecommunications — network function and 5G platform changes

An agent can gather capacity, region, dependency and network-segmentation context for a change. Terraform produces the plan; policy checks validate approved images, encryption, tags and network boundaries. Integration and resilience tests run before a production approval. After rollout, an operations agent watches latency, availability and resource health and can recommend a documented rollback when thresholds are breached.

### Pharma — validated environments and controlled releases

A release workflow can link versioned infrastructure code, test evidence and a change record. Agents can assemble baseline checks for access, encryption, backup and configuration drift. Quality and validation teams review the evidence and approve the change. The system improves traceability; it does not replace formal validation, quality processes or regulated record controls.

### Banking — secure cloud change validation

A security agent can summarise private endpoint, identity, encryption, network exposure and policy findings. A risk-oriented workflow can correlate the change with service criticality, maintenance windows and approved exceptions. Evidence is attached to the change record. Required controls and human approvals remain hard gates; an agent must never self-approve a financial or regulated production change.

### Insurance — claims platform reliability

An agent can map release metadata to APIs, queues, databases and downstream integrations, then coordinate contract tests and synthetic transactions. After release, it compares error rates and latency with service objectives. If indicators deteriorate, it prepares an incident timeline and suggests the existing mitigation runbook for an engineer to approve.

## 5. Security and governance checklist

- Use Microsoft Entra identities and least-privilege access for each agent/tool integration.
- Keep secrets in Azure Key Vault; pass references or short-lived credentials, not secret values, into prompts.
- Restrict tools to explicit operations and validated input schemas.
- Separate read-only analysis from write-capable actions.
- Require human approval for production changes, access changes and destructive operations.
- Treat repository content, logs and external documents as untrusted input; defend against prompt injection.
- Retain tool-call traces, agent versions, plan artifacts, approvals and deployment evidence.
- Apply network isolation and data-handling controls appropriate to the workload.
- Evaluate agent output against a test set before changing prompts, tools or models in production.

Foundry's [agent overview](https://learn.microsoft.com/en-us/azure/foundry/agents/overview) describes managed agent runtime, toolboxes, identity, security and observability. For multi-agent process design, see [Build a workflow in Microsoft Foundry](https://learn.microsoft.com/en-us/azure/foundry/agents/concepts/workflow).

## 6. How to measure whether it helps

Start with a baseline and measure a small pilot. Useful indicators include mean time to understand a failed pipeline, time spent preparing change evidence, percentage of agent recommendations accepted after review, false-positive rate, policy-gate pass rate and time to assemble an incident timeline. Do not optimise for the number of autonomous actions. Optimise for safe, explainable outcomes and less repetitive engineering effort.

## Closing thought

The strongest Agentic DevOps design is not a model with unrestricted access to production. It is a governed engineering system: agents interpret context and coordinate tools; CI/CD, Terraform and policy engines perform deterministic checks; people retain authority over important changes; and observability makes every step reviewable.

That is the practical path from a traditional pipeline to agent-assisted cloud delivery.

---

*About the author: Prince Kumar is a Cloud Engineering Consultant at KPMG Global Services, with approximately six years of experience across cloud engineering, DevOps, infrastructure automation and hybrid-cloud modernisation. His professional interests include Azure, Terraform, CI/CD and Agentic AI.*

*This article is an educational reference design. Industry scenarios are illustrative and do not identify or disclose client environments.*
