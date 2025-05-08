**Status**: Accepted  
**Date**: 2024-XX-XX  
**Category**: Architectural Decision Record (ADR)  
**Context**: Project structure and separation of concerns

---

## 📌 Context

The project manages GitHub repositories in a declarative, automated way. It involves:

- Fetching existing GitHub repo metadata (for original repos or forks)
- Storing that metadata in a standard YAML format
- Applying repository settings via Terraform to maintain desired state

Initially, both functionalities were being considered in a single codebase. However, we identified long-term benefits in separating them.

---

## 🧠 Decision

We split the project into two distinct features within the repository:

- **`feature/github-repo-importer/`**  
  Responsible for reading and extracting repository configuration from GitHub via API, converting it into a YAML format, and moving it into the provisioning structure.

- **`feature/github-repo-provisioning/`**  
  Manages declarative Terraform code and modules to provision or update GitHub repositories based on YAML definitions.

---

## ✅ Justification

- **Separation of Concerns**:  
  Importing data and provisioning infrastructure are distinct responsibilities that benefit from being isolated.

- **Tooling Independence**:
    - The **importer** is written in **Golang**, tailored for fast CLI processing and GitHub API interaction.
    - The **provisioner** uses **Terraform**, which is declarative and stateful by nature.

- **Simplified Workflows**:
    - Importer workflow creates YAML and PRs automatically.
    - Provisioner focuses solely on validation, planning, and applying YAML-defined state.

- **Modular CI/CD Pipelines**:  
  Each component can have its own GitHub Actions workflow, tailored to its role (import vs apply).

- **Future Extensibility**:  
  Enables possible reuse of the importer tooling in other orgs or projects, without carrying Terraform dependencies.

---

## 🔁 Alternatives Considered

- **Single Unified Codebase**:
    - Would complicate testing and CI pipelines.
    - Increased coupling between imperative Go code and declarative HCL.

---

## 🧩 Consequences

- Requires clear interface (YAML format) between importer and provisioner.
- Documentation and onboarding must clarify the boundary and flow between the two features.
- Slightly more complex repo structure, but with clearer responsibilities.

