# Etiquetar

[![npm @etiquetar/etiquetar](https://img.shields.io/npm/v/@etiquetar/etiquetar?label=npm%20etiquetar)](https://www.npmjs.com/package/@etiquetar/etiquetar)
[![npm @etiquetar/etiquetar-semver](https://img.shields.io/npm/v/@etiquetar/etiquetar-semver?label=npm%20etiquetar-semver)](https://www.npmjs.com/package/@etiquetar/etiquetar-semver)
[![GitHub Marketplace](https://img.shields.io/badge/Marketplace-Etiquetar-orange)](https://github.com/marketplace/actions/etiquetar)

Configurable [Semantic Versioning (SemVer)](https://semver.org/) and label-based release automation for GitHub, with GitHub as the initial target platform.

## Packages

| Package | One-line description | Install | Source & config |
| --- | --- | --- | --- |
| [`@etiquetar/etiquetar`](https://github.com/etiquetar/etiquetar) | GitHub Action and CLI that calculate the next version from PR and issue labels and optionally emit release artifacts. | [npm](https://www.npmjs.com/package/@etiquetar/etiquetar) · [Marketplace](https://github.com/marketplace/actions/etiquetar) | [Live config: `docs/etiquetar.yml`](https://github.com/etiquetar/etiquetar/blob/main/docs/etiquetar.yml) |
| [`@etiquetar/etiquetar-semver`](https://github.com/etiquetar/etiquetar-semver) | Configurable SemVer CLI and ESM library for reading, bumping and formatting versions. | [npm](https://www.npmjs.com/package/@etiquetar/etiquetar-semver) | [Example config: `docs/etiquetar-semver.yml`](https://github.com/etiquetar/etiquetar-semver/blob/main/docs/etiquetar-semver.yml) |

Each repository is the source of truth for its own configuration. [`etiquetar/docs/etiquetar.yml`](https://github.com/etiquetar/etiquetar/blob/main/docs/etiquetar.yml) is the live config loaded by the action and its workflows; [`etiquetar-semver/docs/etiquetar-semver.yml`](https://github.com/etiquetar/etiquetar-semver/blob/main/docs/etiquetar-semver.yml) is an example configuration, not a file loaded at runtime.

## Quick start

Release automation on `pull_request` (default labels: `fix` → patch, `feature` → minor, `breaking` → major):

```yaml
- uses: actions/checkout@v6
- uses: etiquetar/etiquetar@v0.11.0
  with:
      config: docs/etiquetar.yml
      token: ${{ github.token }}
```

On `push` after a merge, also pass `pull-number` so labels are read from the merged PR.

SemVer CLI, no install required:

```sh
npx @etiquetar/etiquetar-semver --patch 1.2.3
# 1.2.4
```

Full setup, inputs and options live in the [`etiquetar` README](https://github.com/etiquetar/etiquetar#readme) and the [`etiquetar-semver` README](https://github.com/etiquetar/etiquetar-semver#readme).
