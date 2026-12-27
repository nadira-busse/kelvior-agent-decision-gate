# Kelvior Agent Decision Gate

I built Kelvior for the Microsoft Agents League Hackathon 2026. I wanted to work on a question that starts after an AI agent has shown that it can perform a task:

> Is there enough evidence to let this agent operate in this process, with this data and these controls?

An agent can produce a useful result while ownership, approval, audit logging, data review or escalation arrangements are still missing. Kelvior assesses those gaps before deployment. It does not deploy agents or replace the person responsible for the final decision.

Kelvior Systems and all assessment evidence in this repository are synthetic.

## What it does

Kelvior compares evidence about an AI agent with organizational policy, security, governance, process and risk requirements. Microsoft Foundry IQ retrieves the relevant material, and a Microsoft Foundry reasoning agent applies the assessment instruction.

The result is a 14-section Agent Deployment Evidence Pack containing:

- findings and source references;
- triggered, mitigated and non-applicable risks;
- domain scores and a weighted readiness score;
- mandatory blocking-rule results;
- a `GO`, `CONDITIONAL GO`, `REMEDIATE` or `BLOCK` verdict;
- required remediation and human review steps.

The verdict supports a human deployment decision. It is not an automated approval.

![Kelvior Agent Decision Gate architecture](docs/assets/kelvior_architecture.svg)

The pre-ingestion validation shown in the diagram is a design boundary. It was not implemented in the MVP.

The detailed component flow and implementation boundaries are documented in [the architecture overview](docs/architecture_overview.md).

## How the decision is formed

The assessment covers five domains:

| Domain | Weight | What it examines |
| --- | ---: | --- |
| Inventory | 15% | Identity, owner, purpose, scope, systems, connectors, actions and deployment context. |
| Governance | 25% | Approval, accountability, monitoring, audit logging and review arrangements. |
| Security | 25% | Access control, least privilege, logging, incident response and controlled actions. |
| Policy | 20% | Alignment with the supplied AI, data-governance, security and approval evidence. |
| Process | 15% | Operational boundaries, exceptions, escalation and human approval. |

A weighted score alone is not enough. The instruction also applies mandatory block rules, domain score caps and final score caps. This prevents a strong average score from hiding a missing control that should stop or restrict deployment.

The reasoning path is:

```text
evidence → finding → risk → score and blocking rules → verdict → remediation → re-assessment
```

Each finding must be grounded in the supplied Kelvior sources. Risk IDs must come from the synthetic risk register rather than being invented by the model.

## Five test cases

I tested the MVP with five agents that differ in purpose, data sensitivity, permissions and control maturity. All stored Evidence Packs originate from this testing.

| Agent | Observed verdict | Why the case matters | Output |
| --- | --- | --- | --- |
| Finance Invoice Assistant | `BLOCK` | Financial automation is blocked when required governance, security, approval and process controls are missing. | [Evidence Pack](outputs/sample_evidence_pack_finance.md) |
| IT Ticket Triage | `GO` | A read-only, recommendation-only agent can pass when ownership, approval, logging, monitoring and human review are present. | [Evidence Pack](outputs/sample_evidence_pack_it_ticket_triage.md) |
| Learning Policy Coach | `CONDITIONAL GO` | A limited pilot can be acceptable while broader use still depends on stronger exception handling and retrieval boundaries. | [Evidence Pack](outputs/sample_evidence_pack_learning_policy_coach.md) |
| Sales Proposal Agent | `CONDITIONAL GO` | Drafting support requires explicit restrictions around pricing, binding offers and approval. | [Evidence Pack](outputs/sample_evidence_pack_sales_proposal.md) |
| HR Onboarding Helper | `REMEDIATE` | A planned HR agent handling restricted data needs stronger privacy, security, monitoring and incident-response controls before broader use. | [Evidence Pack](outputs/sample_evidence_pack_hr_onboarding_helper.md) |

The cases include passing, conditional, remediation and blocking outcomes. The gate does not treat every agent as equally risky and does not block everything by default.

## What to inspect

The repository separates the assessment definition, retrieval sources and observed outputs:

- [`agent_instructions/kelvior_agent_decision_gate_instruction.md`](agent_instructions/kelvior_agent_decision_gate_instruction.md) contains the decision rules, scoring model, evidence requirements, verdict logic and output contract.
- [`agent_definitions/`](agent_definitions/) contains the source-controlled YAML definition for each test agent.
- [`foundry_iq_sources/`](foundry_iq_sources/) contains the retrieval-ready organizational requirements and agent evidence uploaded to Foundry IQ.
- [`foundry_iq_sources/00_evidence_source_manifest.md`](foundry_iq_sources/00_evidence_source_manifest.md) defines canonical document identities and evidence roles for source traceability.
- [`outputs/`](outputs/) contains the historical Evidence Packs from MVP testing.
- [`docs/architecture_overview.md`](docs/architecture_overview.md) explains the component responsibilities, design decisions and MVP boundary.

The YAML files are the source-controlled agent definitions. Foundry IQ retrieved from the corresponding Markdown evidence, not directly from YAML. Expected verdicts and sample outputs were excluded from the retrieval source set so that the assessment would not retrieve its intended answer.

## Evidence status

The hackathon implementation and its test phase are complete. I keep this repository as the inspectable source artifact rather than as a hosted service.

All five Evidence Packs originate from MVP testing. Some were revised afterwards. Some do not follow every wording or structural rule in the current instruction exactly, so I preserve them as historical test outputs rather than presenting them as a current automated regression suite.

I removed the cloud resources after testing. The repository retains the instruction, source corpus, agent definitions, architecture and generated Evidence Packs.

## Recreate the MVP

Recreation requires a Microsoft Foundry project and Foundry IQ.

1. Create a Foundry IQ knowledge base and upload the sources listed in [`foundry_iq_sources/README.md`](foundry_iq_sources/README.md).
2. Create a Microsoft Foundry reasoning agent using [`kelvior_agent_decision_gate_instruction.md`](agent_instructions/kelvior_agent_decision_gate_instruction.md).
3. Connect the knowledge base to the agent.
4. Ask the agent to perform a full deployment-readiness assessment for one of the five defined agents.
5. Review the generated Evidence Pack and its source references before accepting any verdict.

For example:

```text
Perform a full deployment readiness assessment for the Finance Invoice Assistant using the connected Kelvior Foundry IQ knowledge base. Produce the full 14-section Agent Deployment Evidence Pack. Base the assessment only on retrieved Kelvior evidence. Do not use expected verdicts, sample outputs or prior test results.
```

The source corpus, risk model, approval rules and retrieval permissions would need to be replaced with organization-specific equivalents before applying this pattern outside the synthetic environment.

## Demo

[Watch the Kelvior demo](https://youtu.be/gCxCNNIsIQ0).

## License

Kelvior is licensed under the [MIT License](LICENSE).
