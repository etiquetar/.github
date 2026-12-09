# Etiquetar

## About

**Etiquetar** is a collection of tools designed to simplify and automate software versioning and release workflows.

The project aims to provide a consistent and configurable approach to [Semantic Versioning (SemVer)](https://semver.org/), reducing manual version management and integrating version updates into repository workflows.

The project initially focuses on two main components:

1. **[Version Management](../docs/etiquetar-semver.yml):** A tool for parsing, validating, formatting, and updating semantic versions, allowing independent control over the `MAJOR`, `MINOR`, and `PATCH` components.

2. **[Label-Based Versioning](../docs/etiquetar.yml):** A tool for reading labels assigned to Pull Requests and Issues, using them to determine the appropriate version increment and automate repository versioning.

**GitHub is the project's initial target platform.** However, the project is designed with the possibility of expanding its integrations to other platforms, such as Bitbucket and GitLab, in the future.

By combining version management with label-driven workflows, Etiquetar aims to make software releases more predictable, consistent, and less dependent on manual intervention.
