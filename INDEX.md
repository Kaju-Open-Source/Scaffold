# Kaju OSS scaffold: when to use each file

Copy this folder when starting a project, then replace every `[placeholder]` that applies to your team. The templates are intentionally short: learn the purpose first, then grow them as the project grows.

## Set up now

| File | Why it matters now | Minimum action |
| --- | --- | --- |
| `README.md` | Helps teammates understand the project. | Add the project name, purpose, and basic setup when known. |
| `LICENSE` | Avoids silently making a licensing choice. | Keep the placeholder until maintainers deliberately choose a license; replace it before public release. |
| `CONTRIBUTING.md` | Gives the team one simple workflow. | Choose a communication channel and use the checklist. |
| `CODE_OF_CONDUCT.md` | Sets a respectful learning environment. | Add a real reporting contact. |
| `MAINTAIN.md` | Captures progress and blockers. | Update it after each weekly meeting. |
| `.gitignore` | Keeps secrets and generated clutter out of Git. | Uncomment/add rules after choosing the stack. |

## Add detail later

| File | When to expand it |
| --- | --- |
| `CHANGELOG.md` | When you reach meaningful milestones or prepare releases. |
| `SECURITY.md` | Before public use or once the project has a private reporting route and response process. |

## A note about `src/`

Create a `src/` directory only if it fits the project. This scaffold does not assume a language, framework, or application type.

