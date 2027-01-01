# Connected Robot: Azure Security from Threat Model to Control

This project secures a simulated connected milking robot that sends telemetry to Microsoft Azure, and shows the product-security loop working end to end. I start with a threat model (a data flow diagram, trust boundaries and STRIDE, mapped to MITRE ATT&CK), write each threat up as a testable security requirement, enforce the requirement in Terraform on Azure, prove it with a scanner before and after the fix, test it live against the running system, and detect the attack in the logs. Every control traces back to a threat, and every threat forward to evidence.

## Structure

- `docs/threat-model/`: data flow diagram, STRIDE table, requirements backlog
- `infra/insecure/`: deliberately misconfigured Terraform, the "before"
- `infra/secure/`: the fixed Terraform, each fix tagged with a requirement ID
- `device/`: the simulated robot (Python, X.509 device identity)
- `evidence/`: scan output, attack-test results, KQL queries
- `DECISIONS.md`: why I made each choice, and what I rejected

## Status

- [x] Lab 0: repo and cost guardrails
- [ ] Lab 1: threat model
- [ ] Lab 2: Terraform, insecure vs secure, scanned
- [ ] Lab 3: simulated robot with device identity, live attack tests
- [ ] Lab 4: detection and report

## Scope

A learning lab, not a production system. Device-side controls such as secure boot and signed firmware are stated as requirements, not tested here. All resources are destroyed after each session.
