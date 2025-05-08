**Status**: Accepted  
**Date**: 2024-XX-XX  
**Category**: Architectural Decision Record (ADR)  
**Context**: Infrastructure as Code for GitHub repository provisioning

---

## 📌 Context

This project aims to declaratively manage GitHub repositories and related settings (administration settings, teams, branch protections, rulesets, collaborators) across environments.

To ensure reproducibility, auditability, and team collaboration, we needed a tool to define, track, and apply these settings as code.

---

## 🧠 Decision

We will use **Terraform** as the Infrastructure-as-Code (IaC) engine for GitHub repository management, and **Terraform Cloud** for remote state management, workspace orchestration, and collaboration.

---

## ✅ Justification

### Why Terraform?

- **GitHub Provider**: The [Terraform GitHub Provider](https://registry.terraform.io/providers/integrations/github/latest) enables fine-grained control of repos, teams, collaborators, and settings.
- **Declarative Model**: Easy to track, diff, and version in Git.
- **Ecosystem Maturity**: Broad adoption, community modules, and rich documentation.

### Why Terraform Cloud?

- **Remote State Management**: Shared, secure, team-friendly state across environments (dev/prod).
- **Access Controls**: The **Standard pricing tier** includes team access management and workspace-level permissions.
- **CI/CD Integration**: GitHub Actions trigger Terraform Cloud plans and applies directly.
- **Auditing and Logs**: Provides full history of runs, changes, approvals, and applies.

---

## 🔁 Alternatives Considered

- **Local Terraform + GitHub Actions only**:
    - Requires custom state backend setup (e.g. S3 + DynamoDB).
    - Difficult to share state across users and environments securely.
    - No built-in access controls or run approvals.

- **Pulumi**:
    - Offers IaC with general-purpose languages, but less mature GitHub integration.
    - Steeper learning curve for non-developer ops contributors.
    - Lacked native integration with GitHub Actions and our team’s existing IaC workflows.

- **GitHub Settings via Manual Scripts**:
    - Hard to track, diff, or review.
    - Not scalable or auditable.
    - Prone to configuration drift.

---

## 🧩 Consequences

- Introduces Terraform Cloud as a dependency (requires team onboarding).
- Terraform state must be managed via TFC workspaces.
- Requires contributor familiarity with HCL and the Terraform plan/apply lifecycle.

