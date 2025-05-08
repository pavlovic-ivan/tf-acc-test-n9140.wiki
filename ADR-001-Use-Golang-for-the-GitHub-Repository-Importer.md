**Status**: Accepted  
**Date**: 2024-XX-XX  
**Category**: Architectural Decision Record (ADR)  
**Context**: Language selection for GitHub automation tooling

---

## 📌 Context

The project requires a tool to interface with the GitHub API in a complex and performance-sensitive way. This tool will:

- Retrieve repository metadata
- Parse and structure branch protections, collaborators, teams, and rulesets
- Transform that data into internal YAML representations

The importer is a standalone CLI-like utility that interacts with GitHub APIs directly and integrates into GitHub Actions workflows.

---

## 🧠 Decision

We will use **Golang** to implement the GitHub repository importer.

---

## ✅ Justification

- **Strong GitHub API SDK**: Google's [official Go SDK](https://github.com/google/go-github) is mature, well-maintained, and widely adopted.
- **Concurrency Model**: Golang’s lightweight goroutines make it efficient for parallel GitHub API calls (e.g., batch fetching settings).
- **Deployment Simplicity**: Go can be compiled to a single binary, simplifying distribution inside GitHub Actions or Docker.
- **Performance**: Go offers low memory overhead and high speed for CLI tools.
- **Maintainability**: Golang’s type system and readability improve maintainability over time for teams familiar with typed languages.

---

## 🔁 Alternatives Considered

- **Java**: Offers robust HTTP libraries and tooling, but adds complexity due to:
    - Heavy JVM-based runtime
    - Longer build/deploy cycles
    - Less ergonomic for CLI tooling
- **JavaScript/TypeScript (Node.js)**: Common in GitHub Actions, but not ideal for heavy CLI tooling or API-intensive backend logic.
- **Terraform provider alone**: Not suitable for gathering and transforming metadata outside the IaC execution model.

---

## 🧩 Consequences

- Introduces Go as a required tool in the toolchain.
- Requires basic Go knowledge for contributors working on the importer.
- Simplifies CI/CD packaging and runtime environment (no interpreter needed).
- Terraform providers are written in Go, so this decision aligns with existing tooling.
