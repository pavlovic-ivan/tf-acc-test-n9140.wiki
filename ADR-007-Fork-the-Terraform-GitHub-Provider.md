**Status**: Accepted  
**Date**: 2025-02-28  
**Category**: Infrastructure / Integration Decision Record  
**Context**: GitHub integration via Terraform Cloud

---

## 📌 Context

The Terraform GitHub provider is used to manage GitHub resources declaratively as part of the provisioning workflow. While generally feature-rich and maintained by HashiCorp/integrations, it lacked critical functionality at the time of integration.

Several urgent issues blocked key delivery milestones. These included bugs or missing support for newer GitHub API features necessary for automated repo provisioning and governance at G-Research.

---

## 🧠 Decision

We forked the official [`integrations/github`](https://github.com/integrations/terraform-provider-github) provider, made targeted patches, and began using the fork as a **private provider** hosted in Terraform Cloud.

---

## 🔍 Key Fixes Introduced

1. **Support for `required_code_scanning_tool` in Rulesets**
    - Version `6.5.0` of the official provider did not support this field.
    - This was a blocking issue, as code scanning is a compliance requirement in our repos.

2. **Incorrect Team Collaborator Classification**
    - A bug in the provider's GraphQL response handling caused **teams** to be misclassified as **users**.
    - This broke downstream logic related to access enforcement and Terraform drift detection.
    - The bug is fixed in our fork but still unresolved in the upstream provider (at the moment of writing this ADR).

---

## ✅ Justification

### 🔧 Immediate Unblocking

- We required a few specific fixes that were **time-sensitive and delivery-blocking**.
- Waiting for upstream reviews and merges would have significantly delayed project milestones.

### 🚀 Temporary Fork Strategy

- Our fork is intended to be **short-lived**.
- We plan to contribute the changes back upstream once stabilized and, when feasible, **return to the official provider**.

### ⚙️ Secure Integration with TFE

- The patched provider is built and versioned internally.
- It is uploaded to our **Terraform Cloud private registry**, and consumed via standard `required_providers` blocks.

---

## 🔁 Alternatives Considered

### 1. **Wait for Upstream Fixes**

- Too slow for project timelines.
- Several upstream issues or PRs were already pending for months.

### 2. **Work Around in Terraform**

- Would result in fragile or overly complex Terraform configurations.
- Misses the benefit of treating GitHub as a declarative resource model.

---

## 🧩 Consequences

- **Maintenance Overhead**: We must periodically rebase onto upstream, and ensure compatibility.
- **Upgrade Complexity**: Updates to our fork need regression testing.
- **Transition Plan**: We aim to **upstream our patches** and transition back to the official provider once our changes are accepted.

Despite these costs, the decision has unblocked the project and improved delivery speed significantly.