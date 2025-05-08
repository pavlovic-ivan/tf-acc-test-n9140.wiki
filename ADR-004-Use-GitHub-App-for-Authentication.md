**Status**: Accepted  
**Date**: 2024-XX-XX  
**Category**: Security / Integration Decision Record (ADR)  
**Context**: Authentication for GitHub API access

---

## 📌 Context

This project interacts extensively with the GitHub API to:

- Import repository metadata (settings, teams, branch protections, collaborators, rulesets)
- Apply changes declaratively through Terraform
- Manage resources across multiple repositories in the G-Research GitHub organization

An authentication mechanism was required that could meet both security and operational requirements for automation.

---

## 🧠 Decision

We chose to use a **GitHub App** as the primary authentication mechanism when interacting with the GitHub API from both:

- The Go-based importer
- Terraform (via the GitHub provider)

---

## ✅ Justification

### 🔐 Security and Least Privilege

- **Fine-grained Permissions**:  
  GitHub Apps allow precise control over what the app can access (e.g. read-only on teams, write access on repos).
- **Scoped to the Organization**:  
  The app can be installed in the G-Research org and only operate within its scope.

### ⚙️ Operational Benefits

- **Installations per Environment**:  
  Separate app installations (e.g., for dev/prod) allow for clear audit and sandboxing.
- **Rotating Credentials**:  
  GitHub Apps use short-lived JWTs and installation tokens, improving secret hygiene over long-lived PATs.

### 🤝 Compatibility

- Works seamlessly with both:
    - The Terraform GitHub provider (`token` via installation access token)
    - Custom Go importer (authenticating requests via app token)

---

## 🔁 Alternatives Considered

### 1. **Personal Access Token (PAT)**

- Hard to scope securely (broad user-linked permissions)
- Must be rotated manually and tied to a specific user account
- Not suitable for long-lived automation

### 2. **GitHub Actions Token**

- Only available within the context of GHA workflows
- Not usable in local development

### 3. **OAuth App**

- Designed for user-to-server auth, not server-to-server automation
- More suitable for frontend/user-based flows

---

## 🧩 Consequences

- Adds operational complexity: requires setting up and managing GitHub App credentials (App ID, private key, installation ID).
- Improves long-term security posture and auditing.
- Yet another app in the list of GitHub Apps to manage.

