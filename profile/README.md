# Etiquetar

## About

**Etiquetar** is a collection of tools designed to simplify and automate software versioning and release workflows.

The project aims to provide a consistent and configurable approach to [Semantic Versioning (SemVer)](https://semver.org/), reducing manual version management and integrating version updates into repository workflows.

The project initially focuses on two main components:

1. **[Label-Based Versioning — `@etiquetar/etiquetar`](https://github.com/etiquetar/etiquetar):** a tool for reading labels assigned to Pull Requests and Issues, using them to determine the appropriate version increment and automate repository versioning. Its configuration lives in the [etiquetar repository](https://github.com/etiquetar/etiquetar/blob/main/docs/etiquetar.yml).

2. **[Version Management — `@etiquetar/etiquetar-semver`](https://github.com/etiquetar/etiquetar-semver):** a configurable CLI for reading, formatting and bumping semantic versions, with optional YAML, JSON or TOML configuration files. Its configuration lives in the [etiquetar-semver repository](https://github.com/etiquetar/etiquetar-semver/blob/main/docs/etiquetar-semver.yml).

**GitHub is the project's initial target platform.** However, the project is designed with the possibility of expanding its integrations to other platforms, such as Bitbucket and GitLab, in the future.

By combining version management with label-driven workflows, Etiquetar aims to make software releases more predictable, consistent, and less dependent on manual intervention.
