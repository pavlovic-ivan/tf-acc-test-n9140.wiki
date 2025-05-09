**Status**: Accepted  
**Date**: 2024-09-20  
**Category**: Architectural Decision Record (ADR)  
**Context**: Repository provisioning abstraction

---

## 📌 Context

In the provisioning part of the project, we manage GitHub repositories, including:

- Repository metadata and administration settings
- Default branch
- Visibility
- Collaborators and teams
- Branch protection rules
- Security settings

Terraform provides a native GitHub provider, but working with raw resources directly is verbose, repetitive, and error-prone — especially across multiple repositories.

---

## 🧠 Decision

We chose to use the [`mineiros-io/terraform-github-repository`](https://github.com/mineiros-io/terraform-github-repository) community module to define and manage GitHub repositories in a reusable, maintainable way, and we chose to **vendor** it.

---

## ✅ Justification

- **Comprehensive Coverage**:  
  The module wraps all critical GitHub repository features: topics, webhooks, branch protection, collaborators, teams, and more.

- **Stability and Maintenance**:  
  Not actively maintained by Mineiros, but used internally as well and has a good track record of stability. 
    The
- **Input Validation and Defaults**:  
  Reduces boilerplate through sensible defaults and input constraints

- **Modular Integration**:  
  Cleanly integrates into our `repo_configs/[env]/[new|generated]/` YAML-driven provisioning model with minimal wrapper code.

- **Documentation Quality**:  
  Clear examples and consistent naming conventions reduce onboarding time and implementation errors.

---

## 🔁 Alternatives Considered

- **Direct Use of `github_repository` and Related Resources**:
    - Very and verbose
    - Higher chance of misconfiguration
    - Would require duplicating the abstraction work already done in Mineiros

- **Other Community Modules**:
    - Some were outdated or lacked full coverage of GitHub features
    - Mineiros stood out in both GitHub Stars and documentation quality

- **Writing a Custom Module In-House**:
    - Duplicates effort without meaningful added value
    - Requires ongoing maintenance for breaking provider changes

---

## 🧩 Consequences

- We are not tied to Mineiros’ module structure and versioning
- We are not tracking breaking changes across Mineiros module and GitHub provider updates.
- We miss on occasional contributes.
- Above is not a blocker for us, because it's not actively maintained, and we need to adapt to Github API changes anyway.
