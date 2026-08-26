# Foundry IQ source set

This folder contains the synthetic evidence retrieved by Foundry IQ when Kelvior assesses an AI agent.

The MVP uses one Foundry IQ knowledge base. The source set combines:

- organizational requirements: enterprise context, AI policy, data-governance policy, security policy, approval procedure and risk register;
- agent-specific evidence: purpose, ownership, scope, systems, data, actions, deployment status and implemented controls;
- a source manifest that defines canonical document identities and evidence roles.

Generated Evidence Packs, test results and expected verdicts do not belong in this source set.

## Upload set

Upload these twelve files to the Foundry IQ knowledge base:

| File | Evidence role |
| --- | --- |
| `00_evidence_source_manifest.md` | Canonical document IDs, titles and evidence roles. |
| `01_kelvior_enterprise_context_excerpt.md` | Organizational context, business processes and systems. |
| `02_kelvior_ai_policy.md` | AI-governance and approval requirements. |
| `03_kelvior_data_governance_policy.md` | Data classification, ownership and review requirements. |
| `04_kelvior_security_policy.md` | Access, logging, monitoring and incident-response requirements. |
| `05_agent_approval_procedure.md` | Approval states, human oversight and re-assessment requirements. |
| `06_enterprise_risk_register_excerpt.md` | Canonical risks and risk IDs used by the assessment. |
| `07_finance_invoice_assistant_evidence.md` | Finance Invoice Assistant evidence. |
| `08_it_ticket_triage_evidence.md` | IT Ticket Triage evidence. |
| `09_learning_policy_coach_evidence.md` | Learning Policy Coach evidence. |
| `10_sales_proposal_agent_evidence.md` | Sales Proposal Agent evidence. |
| `11_hr_onboarding_helper_evidence.md` | HR Onboarding Helper evidence. |

The organizational sources and the source for the agent being assessed must both be retrievable. The reasoning agent needs the first group to determine what is required and the second to determine what is documented about the agent.

## Files intentionally excluded

Do not upload:

- files under `../outputs/`;
- expected verdicts or weighted scores;
- previous Foundry results;
- local validation results;
- the root repository README.

Uploading a previous conclusion would allow the reasoning agent to retrieve the answer it is meant to derive. The intended path is:

```text
source evidence → finding → risk → score and blocking rules → verdict
```

## YAML and retrieval-ready Markdown

The source-controlled agent definitions are stored in [`../agent_definitions/`](../agent_definitions/). Foundry IQ does not retrieve directly from those YAML files.

Each agent therefore also has a Markdown evidence document in this folder. The two representations have different roles:

| Representation | Role |
| --- | --- |
| YAML in `agent_definitions/` | Source-controlled reference definition for the agent. |
| Markdown in `foundry_iq_sources/` | Retrieval-ready evidence used during an assessment. |

The Markdown version contains the operational facts needed for assessment but excludes the expected or previously generated outcome.

## Source identity

[`00_evidence_source_manifest.md`](00_evidence_source_manifest.md) maps each retrieval document to its canonical document ID, title and evidence role.

The Decision Gate instruction uses this mapping for the evidence-reference section of an Agent Deployment Evidence Pack. A filename or knowledge-base label is not treated as a document ID, and the model must not invent source or risk identifiers.

The manifest is itself retrieval-visible so the mapping is available during assessment.

## Related artifacts

- The assessment and output rules are defined in [`../agent_instructions/kelvior_agent_decision_gate_instruction.md`](../agent_instructions/kelvior_agent_decision_gate_instruction.md).
- The system flow is explained in [`../docs/architecture_overview.md`](../docs/architecture_overview.md).
- Evidence Packs generated during MVP testing are stored separately in [`../outputs/`](../outputs/).

Kelvior Systems and every document in this source set are synthetic. No real customer, employee, vendor or confidential organizational data is included.
