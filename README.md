# Enterprise AI Security Snapshot Audit

## Executive Summary

The AI Customer Support Assistant uses a large language model (LLM) to answer customer questions. It can reduce wait times and provide more consistent answers. The overall scenario-based risk rating is **Moderate**. Prompt injection is the highest-rated threat because it could cause the assistant to ignore support rules or produce misleading answers.

## System Overview

The assistant answers customer questions using the company FAQ database and product catalog. Customer questions are the system's user input and may contain sensitive information. The scenario specifies an LLM but does not identify its provider, model name, or version.

## Threat Matrix

| Threat | NIST AI attack category | Business impact | Risk | Proposed control |
| --- | --- | --- | --- | --- |
| Prompt injection | Evasion / direct prompt injection | The assistant could ignore support rules or give unauthorized or misleading answers. | High | Screen user input and check responses against support rules. |
| Data disclosure | Privacy / data | Sensitive information could appear in a response or be exposed through support logs. | Medium | Restrict data access and redact sensitive information from outputs and logs. |
| Data poisoning | Poisoning / data poisoning | Unauthorized changes to FAQ or catalog entries could cause the assistant to give incorrect product or policy information. | Medium | Restrict who can edit source records and require review before publishing changes. |

Reference: [NIST AI 100-2e2025, Adversarial Machine Learning Taxonomy](https://doi.org/10.6028/NIST.AI.100-2e2025)

## Security Controls

- **Input validation** screens customer questions for attempts to override support rules.
- **Output monitoring** flags replies that may expose sensitive information or conflict with approved guidance.
- **Access control** gives the assistant read-only access to approved sources and limits who can edit those sources.
- **Audit logging** records security events and redacts sensitive customer information from logs.

These controls are proposed for the scenario. Their deployment and effectiveness have not been verified.

## Audit Conclusion

Overall risk is **Moderate**. Confidentiality and integrity risks are **Medium**, and availability risk is **Low** for this snapshot. Prioritize prompt filtering, expand output monitoring, schedule regular security reviews, and document who owns each control. Confirm applicable privacy and retention requirements before storing customer conversations.

## AI Use Disclosure

AI-assisted tools were used to support the development of this project. All outputs were reviewed, validated, and edited by the student prior to submission. The student accepts responsibility for the accuracy and completeness of the final deliverables.
