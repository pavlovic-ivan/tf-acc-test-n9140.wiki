# Github Configuration Self Service: Project Purpose and Motivation

---

## 🎯 Context

Managing GitHub repository settings manually across dozens or hundreds of repositories has become inefficient and fragile. Existing ad-hoc methods have led to inconsistent configurations, missing protections, and difficulty tracking changes over time.

---

## 🧠 Decision

We initiated this project to **automate and codify GitHub repository configuration** using:

- GitHub Actions for workflow automation
- Golang tooling to extract and transform GitHub metadata
- Terraform Cloud to enforce and track infrastructure state

---

## 📈 Benefits

- Version-controlled and peer-reviewed repository configurations
- Reproducible state across environments
- Reduced administrative overhead
- Integration with existing GitHub and Terraform workflows

---

## 🧭 Consequences

- Initial investment in bootstrapping Terraform and workflows
- Requirement to define new repo configurations declaratively in YAML
- Tight coupling to GitHub APIs and Terraform provider support

> [!NOTE]
> Many ADRs have been written retroactively, making it hard to track down the exact date of the decision. Don't take the dates too seriously.