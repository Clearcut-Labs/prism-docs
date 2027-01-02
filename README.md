# Clearcut Labs Documentation

A navigation index for maintained documentation across Clearcut Labs software and research projects. Product behavior, installation instructions, and release details stay in the repository that owns them; this repository links to those canonical sources.

## Start by task

| I want to… | Start here |
| --- | --- |
| Install the Prism AI Windows application | [Windows installation guide](https://github.com/Clearcut-Labs/Prism-Ai/blob/Main/docs/installation.md) |
| Complete a first research session | [Prism AI first session](https://github.com/Clearcut-Labs/Prism-Ai/blob/Main/docs/first-session.md) |
| Explore the Prism AI browser preview | [Browser workspace guide](https://github.com/Clearcut-Labs/Prism-Ai/blob/Main/docs/browser-demo.md) |
| Use local models with Ollama | [Local models guide](https://github.com/Clearcut-Labs/Prism-Ai/blob/Main/docs/local-models.md) |
| Understand Prism Zero's validation boundaries | [Prism Zero validation notes](https://github.com/Clearcut-Labs/prism-zero/blob/main/VALIDATION.md) |
| Recover a commit from a local Git reflog | [Prism Git Panic user guide](https://github.com/Clearcut-Labs/prism-git-panic/blob/main/docs/guide.md) |
| Use the Prism SDK URL helper | [Prism SDK usage example](https://github.com/Clearcut-Labs/prism-sdk#usage-example) |
| Read about NEXORA and its proposed research | [NEXORA handbook](https://github.com/Clearcut-Labs/nexora/blob/main/HANDBOOK/README.md) |

## Project map

| Project | Scope | Status |
| --- | --- | --- |
| [Prism AI](https://github.com/Clearcut-Labs/Prism-Ai) | Windows-first research and writing workspace. | Development release; Windows qualification is incomplete and the installer is not code-signed. |
| [Prism AI Web Workspace](https://github.com/Clearcut-Labs/pr) | Browser entry point for the Prism AI preview. | Preview and redirect surface, not the Windows application. |
| [Prism Zero](https://github.com/Clearcut-Labs/prism-zero) | Offline-first candidate verification and local dataset curation. | Active development; configured checks do not establish general correctness. |
| [Prism Git Panic](https://github.com/Clearcut-Labs/prism-git-panic) | Read-only-first local Git reflog recovery CLI. | Early-stage CLI; review the safety contract before use. |
| [Prism SDK](https://github.com/Clearcut-Labs/prism-sdk) | TypeScript helper for normalizing and joining endpoint URLs. | Early-stage, version 0.1.0. |
| [NEXORA](https://github.com/Clearcut-Labs/nexora) | Research into Capability-Constructive Intelligence. | Research only; no working AI system or benchmark results are published. |
| [Clearcut Labs shared files](https://github.com/Clearcut-Labs/.github) | Organization profile, brand assets, and community policies. | Organization-wide reference. |

No project is described here as independently qualified for production use. Project status can change; check the owning repository and its release notes before relying on a build.

## Repository development

This repository is a documentation index rather than a product runtime. It requires Node.js 22 or newer for Markdown validation; this repository has no TypeScript application to compile.

```bash
git clone https://github.com/Clearcut-Labs/prism-docs.git
cd prism-docs
npm run lint
```

Use the repository [contribution guide](CONTRIBUTING.md) for documentation changes. Update links here only after confirming the destination exists and is the canonical guide.

## Organization policies

- [Contribution guide](https://github.com/Clearcut-Labs/.github/blob/main/CONTRIBUTING.md)
- [Security policy](https://github.com/Clearcut-Labs/.github/blob/main/SECURITY.md)
- [Code of Conduct](https://github.com/Clearcut-Labs/.github/blob/main/CODE_OF_CONDUCT.md)

Clearcut Labs · Focused software. Clear thinking.
