# Architecture overview

Kelvior separates the evidence about an AI agent from the organizational requirements used to assess it. Foundry IQ retrieves both kinds of evidence, and one Microsoft Foundry reasoning agent applies the decision rules defined in the project instruction.

The output is an Agent Deployment Evidence Pack. It exposes the sources, findings, risks, scores, blocking-rule results and remediation behind a verdict. The verdict supports a human deployment decision; it does not execute that decision.

![Kelvior Agent Decision Gate architecture](assets/kelvior_architecture.svg)

The pre-ingestion validation shown in the diagram is a design boundary. It was not implemented in the MVP and is separate from the functionality that was built and tested.

## Component flow

| Component | Repository evidence | Responsibility |
| --- | --- | --- |
| Agent definitions | [`agent_definitions/`](../agent_definitions/) | Source-controlled YAML describing each test agent's identity, purpose, scope, systems, data, actions and controls. |
| Retrieval-ready agent evidence | Agent-specific files in [`foundry_iq_sources/`](../foundry_iq_sources/) | Markdown representation of the agent facts made available through Foundry IQ. |
| Organizational evidence | Policies, approval procedure and risk register in [`foundry_iq_sources/`](../foundry_iq_sources/) | Defines the requirements against which an agent is assessed. |
| Evidence Source Manifest | [`00_evidence_source_manifest.md`](../foundry_iq_sources/00_evidence_source_manifest.md) | Maps retrieval documents to canonical document IDs, titles and evidence roles. |
| Foundry IQ knowledge base | Configured during the MVP | Retrieves relevant Kelvior evidence for an assessment. |
| Decision Gate | [`kelvior_agent_decision_gate_instruction.md`](../agent_instructions/kelvior_agent_decision_gate_instruction.md) | Applies audit domains, scoring, blocking rules, risk classification, evidence rules and verdict logic. |
| Evidence Pack | [`outputs/`](../outputs/) | Records the generated assessment and the reasoning path behind its verdict. |
| Human deployment decision | Outside Kelvior | Accepts, rejects or requests remediation based on the Evidence Pack and the organization's own authority structure. |

The runtime path is:

```text
agent evidence + organizational requirements
→ Foundry IQ retrieval
→ Kelvior Decision Gate
→ Agent Deployment Evidence Pack
→ human deployment decision
```

## Evidence model

Kelvior uses two evidence groups.

**Agent evidence** describes the system being assessed. It includes the agent's owner, purpose, intended users, deployment scope, connected systems, data classifications, allowed actions and existing controls.

**Organizational evidence** defines what that agent must satisfy. The synthetic Kelvior source set contains AI, data-governance and security policies, an approval procedure and a risk register.

The YAML agent definitions and the retrieval-ready Markdown files have different responsibilities. YAML keeps each agent definition inspectable in source control. Foundry IQ retrieves from the corresponding Markdown representation. Expected verdicts and generated Evidence Packs are excluded from the retrieval source set. The agent performs its assessment using the retrieved evidence and the defined assessment rules.

The complete upload set and the relation between YAML and Markdown are documented in the [`foundry_iq_sources` guide](../foundry_iq_sources/README.md).

## Retrieval and source identity

Foundry IQ supplies the evidence used in an assessment. It does not determine the verdict. Retrieval and reasoning remain separate responsibilities even though they run as part of the same assessment flow.

Every retrieval document contains an explicit document identity. The Evidence Source Manifest maintains the canonical mapping between filenames, document IDs, titles and evidence roles. The Decision Gate instruction uses that mapping when it creates the source-reference section of an Evidence Pack.

This prevents a filename, a knowledge-base label or an invented identifier from silently being presented as a source ID. The manifest supports attribution; it does not contain the agent facts or policy conclusions used to decide the verdict.

## Decision logic

The reasoning agent evaluates five audit domains: Inventory, Governance, Security, Policy and Process. The exact weights, score caps and output rules are defined in the [agent instruction](../agent_instructions/kelvior_agent_decision_gate_instruction.md).

The core decision path is:

```text
evidence → finding → risk → score and blocking rules → verdict → remediation → re-assessment
```

Weighted scoring is only one part of the decision. Mandatory block rules stop a high average score from masking the absence of a control that is required for the assessed deployment scope. Domain and final score caps limit how far an assessment can score when its evidence supports only a pilot or restricted deployment.

The instruction permits four verdicts:

- `GO`: the supplied evidence supports the assessed deployment scope without an active blocking condition;
- `CONDITIONAL GO`: use is acceptable only within stated limits or while specified actions remain open;
- `REMEDIATE`: the agent is not ready for the assessed rollout, but the identified gaps can be addressed and reassessed;
- `BLOCK`: a critical control or condition prevents the assessed deployment.

Remediation is not limited to the `REMEDIATE` verdict. A conditional or blocked assessment can also identify the work required before broader use or re-assessment.

## One reasoning agent

Inventory, Governance, Security, Policy and Process are assessment perspectives within one instruction. They are not separate agents or services.

This kept the hackathon MVP small enough to implement and test while preserving one explicit decision contract. The trade-off is that retrieval, scoring, risk interpretation and output generation are coordinated through the same reasoning agent rather than independently executed components.

The deterministic parts of the design are expressed as instruction rules: valid verdicts, domain weights, mandatory blocks, score caps, risk-ID restrictions and required Evidence Pack sections. The model still interprets retrieved evidence and produces the written assessment. The stored outputs therefore show observed MVP behavior, not a purely deterministic rules-engine result.

## Human decision boundary

Kelvior ends with an Evidence Pack, not with deployment.

Keeping the final decision outside the reasoning agent is intentional. The system presents the assessment, source references, unresolved risks and required remediation to the people who hold the relevant authority. It does not simulate approval by a business owner, security reviewer or governance body.

The Evidence Pack includes a human approval checklist and re-assessment recommendation so those external decisions have a concrete input rather than an unsupported model conclusion.

## Implementation boundary

| Status | Included in this project |
| --- | --- |
| Implemented in the MVP | Synthetic evidence corpus, YAML agent definitions, retrieval-ready Markdown, Evidence Source Manifest, Foundry IQ retrieval, one reasoning-agent instruction, audit-domain assessment, mandatory block logic, weighted scoring, score caps, risk classification and structured Evidence Pack output. |
| Represented but not enforced | Pre-ingestion validation for data scope, sensitivity and sanitization. |
| Intentionally external | Human review and the organizational deployment decision. |
| Not implemented | Live identity or access enforcement, automated approval execution, production monitoring integrations and connections to operational CRM, ERP, HR or ITSM systems. |

Kelvior Systems, its policies, risks, agent definitions and assessment evidence are synthetic. The five stored Evidence Packs in [`outputs/`](../outputs/) originate from MVP testing. Some were revised afterwards.
