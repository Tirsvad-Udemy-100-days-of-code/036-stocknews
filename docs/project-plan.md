# Project Plan

## Metadata
| Key | Value |
| --- | --- |
| ID | PP-001 |
| CrossReference | [BC-001], [SA-001], [MIL-001], [MIL-002], [MIL-003], [MIL-004] |
| Language | en |
| Domain | education |

## Version History
| Date | Status | Author | Reviewer | Change | Commit |
| --- | --- | --- | --- | --- | --- |
| 2026-10-18 | Deprecated | Jens Tirsvad Nielsen | S01 | Initial version | [227594b] |
| 2026-11-16 | Accepted | Jens Tirsvad Nielsen | S01 (AI as stand-in) | Added the baseline gateway (MIL-004) with its schedule row, scope coverage, dependency, risk and Gantt entries; named the Stories of the other gateways; added the scope row for the settings; named who decides a No-Go; noted which Open Issues are superseded (workflows moved to the shared git-workflows of the git host); set the domain to education; reviewed in autonomous mode, not independent | [10c8d5e] |

---

## Purpose

This plan schedules three gateways over the Business Case's constraint of about three days of effort, one pull request per gateway. The baseline gateway ([MIL-004]) was added later, in its own one-week window.

## Planning Assumptions

- Week 1 starts 2026-10-18; the plan ends by 2026-10-23.
- The baseline gateway ([MIL-004]) starts 2026-11-16 and ends 2026-11-23, one week, as the Business Case constraint for it requires. It brings the finished project to the baseline of the framework (decision of S01); the first three gateways keep their dates.
- Phase length: one to two days.
- S01 owns every gateway and is the reviewer; in autonomous mode the AI acts as S01's stand-in and records it in the review.

## Gateway Schedule

| Gateway | Document | Window | Decision date | Owner | Stories | Main deliverable | Milestone |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Foundation | [MIL-001] | 2026-10-18 to 2026-10-19 | 2026-10-19 | S01 | none (technical tasks) | Configured, CI-checked repository | [213](https://git.tirsystem.com/Tirsvad-Udemy-100-days-of-code/036-stocknews/milestone/213) |
| Core features | [MIL-002] | 2026-10-19 to 2026-10-21 | 2026-10-21 | S01 | UC-001 | Tested `stocknews` package | [214](https://git.tirsystem.com/Tirsvad-Udemy-100-days-of-code/036-stocknews/milestone/214) |
| Documentation | [MIL-003] | 2026-10-21 to 2026-10-23 | 2026-10-23 | S01 | none (technical tasks) | README, screenshots, three-language wiki | [215](https://git.tirsystem.com/Tirsvad-Udemy-100-days-of-code/036-stocknews/milestone/215) |
| Framework baseline | [MIL-004] | 2026-11-16 to 2026-11-23 | 2026-11-23 | S01 | none (technical tasks) | The adopted framework release, the wiki sidebar in the framework's shape, the README, licence metadata, the traceability matrix and review records | [551](https://git.tirsystem.com/Tirsvad-Udemy-100-days-of-code/036-stocknews/milestone/551) |

```plantuml
@startgantt
Project starts 2026-10-18
[Foundation] starts 2026-10-18 and ends 2026-10-19
[Foundation Go/No-Go] happens 2026-10-19
[Core features] starts 2026-10-19 and ends 2026-10-21
[Core features Go/No-Go] happens 2026-10-21
[Documentation] starts 2026-10-21 and ends 2026-10-23
[Documentation Go/No-Go] happens 2026-10-23
[Framework baseline] starts 2026-11-16 and ends 2026-11-23
[Baseline Go/No-Go] happens 2026-11-23
@endgantt
```

## Scope Coverage

| Business Case scope item | Gateway |
| --- | --- |
| Repository description and topics, CI workflows | [MIL-001] |
| `pyproject.toml`, `.gitignore`, `Doxyfile`, `constants.py` | [MIL-001] |
| Price, change, news, message and sending | [MIL-002] |
| API keys and the phone number from environment variables or a local `.env` file | [MIL-002] |
| Unit tests | [MIL-002] |
| README, screenshots, `.venv` guide | [MIL-001], [MIL-003] |
| Three-language wiki | [MIL-003] |
| The baseline: framework release, wiki sidebar, README, licence metadata, traceability matrix, review records | [MIL-004] |

## Dependencies

```
Foundation → Core features → Documentation → Framework baseline
```

A No-Go moves every later date by the time of the rework, and S01 decides the new dates. A No-Go on [MIL-004] leaves the program and the earlier gateways as they are.

## Plan Risks

| Risk | Impact | Mitigation |
| --- | --- | --- |
| CI runner or secrets are not available on the git host | Workflows stay red or inactive | The workflows are installed and checked locally; the secrets are listed in the README for S01 |
| The git host API refuses the description or topic call | Metadata stays empty | Report it and set it by hand |
| A continuous integration (CI) check fails on the pull request of [MIL-004] | The merge is delayed past 2026-11-23 | The failure is fixed on the same branch and the checks run again; after three failed rounds on one cause the work stops and S01 decides (trace: success criterion 6 of [BC-001]) |

## Open Issues

- The wiki publishing workflow needs the secret `TOKEN_FOR_GITEA_WIKI` and an enabled wiki, which only S01 can create.
- The milestone publishing workflow needs a secret (`SYNC_TOKEN`) that only S01 can create; until then the issues are created with `sync-project.sh --apply` using the local token.
- Both Open Issues above are superseded: the commit "Use git-workflows and the scoped workflows" (pull request #28) removed `.gitea/workflows/publish-wiki.yml` and `.gitea/workflows/sync-milestones.yml`, because the shared workflows of the git host publish `docs/wiki/`; the tasks that added them stay in [MIL-001] and [MIL-003] as the accepted record. The same commit moved `.gitea/workflows/quality.yml` and `tests.yml` to the shared repository `TirSystem/git-workflows`; the earlier documents still name it `TirSystem/github-action`.
- The plan was accepted without a QC checklist until [MIL-004]; since then it is reviewed against `QC-PP-001` (RC-017).
- Domain: since [MIL-004] the plan, the Business Case and the baseline milestone have the domain `education`. The other documents (Stakeholder Analysis, Use Case Diagram, User Stories, Use Case, System Sequence Diagram, milestones MIL-001 to MIL-003 and the review records RC-001 to RC-015) keep the domain `it` they were accepted with; they are not changed by the baseline, and a change of their domain would need a new review of each.

---

[BC-001]: ./business-case.md
[SA-001]: ./stakeholder-analysis.md
[MIL-001]: ./milestones/mil-001-foundation.md
[MIL-002]: ./milestones/mil-002-core-features.md
[MIL-003]: ./milestones/mil-003-documentation.md
[227594b]: https://git.tirsystem.com/Tirsvad-Udemy-100-days-of-code/036-stocknews/commit/227594bb0fb1d03545a66ddb64df77c61fa92fa8
[MIL-004]: ./milestones/mil-004-framework-baseline.md
[10c8d5e]: https://git.tirsystem.com/Tirsvad-Udemy-100-days-of-code/036-stocknews/commit/10c8d5e95a6f5f8e623869f08793aeaba7565da1
