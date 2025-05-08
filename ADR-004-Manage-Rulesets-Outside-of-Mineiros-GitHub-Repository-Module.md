**Status**: Accepted  
**Date**: 2024-12-27  
**Category**: Architectural Decision Record (ADR)  
**Context**: Repository ruleset provisioning

---

## 📌 Context

The project uses the `mineiros-io/terraform-github-repository` module to manage GitHub repository settings in Terraform. However, as of the time of implementation, the module **did not support GitHub repository rulesets** — a relatively new API feature used to enforce security, review, and commit requirements at the repository level.

Rulesets are essential for enforcing organization-wide standards, including:

- Commit signing requirements
- Review count and approval settings
- Push restrictions
- Required status checks

---

## 🧠 Decision

We manage **rulesets** using native Terraform resources (`github_repository_ruleset`, etc.) defined **outside** the Mineiros module — directly in the `main.tf` file within our provisioning code.

---

## ✅ Justification

- **Unavoidable Gap**:  
  The Mineiros module did not (yet) support rulesets. Waiting for official support would block enforcement of **gr-oss** policies.

- **Terraform Provider Support Exists**:  
  The GitHub Terraform provider [does support rulesets](https://registry.terraform.io/providers/integrations/github/latest/docs/resources/repository_ruleset), so implementing them manually is fully feasible.

- **Clean Separation**:  
  Ruleset definitions are modular and logically distinct from the rest of repository configuration, making them safe to manage separately.

- **Minimal Overlap**:  
  Managing rulesets outside the module does not create significant duplication or interference with other parts of the repo config.

---

## 🔁 Alternatives Considered

- **Fork and Patch the Mineiros Module**:
    - Adds maintenance overhead and reduces upgradeability.
    - High friction for syncing with upstream.

- **Wait for Upstream Support**:
    - Would delay security enforcement.
    - No ETA or roadmap visibility on support for rulesets.

- **Drop Ruleset Enforcement**:
    - Unacceptable — weakens compliance and governance controls.

---

## 🧩 Consequences

- Slight increase in provisioning code complexity (`main.tf` contains both module usage and native resources).
- Opportunity exists to re-integrate rulesets into the module in future versions when support becomes available.
