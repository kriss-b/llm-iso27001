---
name: operate-isms
description: Operate an ISO 27001 / ISO 42001 / NIS 2 information security management system stored as markdown in this repository. Use when the user asks to instantiate, review, update, or run compliance checks against their ISMS, policies, risk register, or Statement of Applicability.
license: MIT
metadata:
  version: "1.0"
---

# Operate the ISMS

Follow [AGENTS.md](../../AGENTS.md) in the target ISMS checkout. Obtain
human approval for SoA status changes. Mark a control implemented only
with supporting documentation and evidence.

## Checks

Find the check in the framework's `checks/` directory. Read thresholds from
the governing policy or procedure. Cite the evidence for each pass or failure.
Apply explicit failure criteria for missing records. If access or a threshold
is missing, explain what remains unverified. Examples and blank templates
cannot establish a pass.
