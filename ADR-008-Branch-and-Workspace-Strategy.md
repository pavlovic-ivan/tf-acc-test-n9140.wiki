**Status**: Accepted  
**Date**: 2025-XX-XX
**Category**: Infrastructure / Workflow Decision Record  
**Context**: Branching strategy for environment separation

---

## 📌 Context

In the context of managing GitHub repositories with Terraform, the need arose for a clear separation between **development** and **production** environments. The separation not only ensures safe and tested changes but also enables more granular control over how Terraform applies configurations across environments.

---

## 🧠 Decision

We decided to maintain two distinct **branches** (`dev` and `prod`) in the GitHub repository, with each branch corresponding to a separate **Terraform Cloud workspace**:

- **`dev` branch** → **`dev` workspace** in Terraform Cloud
- **`prod` branch** → **`prod` workspace** in Terraform Cloud

This separation allows for different versions of the infrastructure, but also importer code,  to be tested in `dev` before being deployed to `prod`, which is critical for reducing risk and managing production workloads.

---

## ✅ Justification

### 🌱 Clear Environment Separation

- Using separate branches for `dev` and `prod` ensures clear and deliberate transitions between environments.
- Changes can be fully tested in the `dev` workspace before being promoted to `prod`.

### 🔒 Better Control and Security

- The `prod` workspace has stricter access controls, ensuring that only approved changes make their way into production.
- Sensitive production settings or configurations are protected by having a separate set of variables and workspaces for each environment.

### 📈 Continuous Integration and Deployment

- The `dev` workspace is used for testing changes and experimentation.
- The `prod` workspace holds the validated, ready-to-apply configurations that are deployed after thorough testing and manual review of any changes.

### 🌍 Collaboration and Workflow

- Developers work in the `dev` branch and submit PRs to `prod` only after thorough validation, review, and CI pipeline success.
- This branching strategy helps ensure a **safe and predictable promotion** of changes from one environment to the next.

---

## 🔁 Alternatives Considered

### 1. **Single Branch and Workspace**

- **Rejected**: A single branch would have created risks for direct changes to production and hindered the validation of changes.
- Lack of clear separation between environments would make managing Terraform state for dev and prod resources in a single workspace more complex and error-prone.

### 2. **Multiple Repositories for `dev` and `prod`**

- **Rejected**: Introducing two separate repositories for dev and prod would lead to duplication of configuration and increased overhead for repository management.
- It would also complicate our GitHub actions, PR workflows, and Terraform state management.

---

## 🧩 Consequences

- **Increased Complexity**: Two separate branches and workspaces introduce some extra complexity in terms of configuration management and workflow enforcement.
- **Branch Management**: It is crucial that the `dev` branch is consistently merged into `prod` after appropriate testing.
- **Testing Coverage**: The `dev` workspace acts as a test bed for all changes before they reach production.
- **Resource Duplication**: We need to ensure that `dev` and `prod` use independent Terraform workspaces and backend configuration to avoid mixing state.

---

## 🔧 Implementation Notes

- Terraform workspaces are tied to specific branches:
    - `dev` branch triggers the `dev` workspace in Terraform Cloud.
    - `prod` branch triggers the `prod` workspace in Terraform Cloud.
- Separate `terraform.tfvars` files are used to configure workspace-specific variables (e.g., credentials, API keys, environment-specific settings).
- GitHub Actions workflows are set up to target the appropriate branch and Github Actions' environments
- We can reach a state where dev and prod branch are different, because of their nature, but we are working towards a state where they are the same. For example, our end users will almost always create a PR to the prod branch to add a new repo configuration, while any developer/contributor to the importer or provisioner code will first create a PR to dev branch. There is a clear distinction between an infra change vs logic change.
