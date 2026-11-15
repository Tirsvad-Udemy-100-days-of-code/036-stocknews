# Traceability Matrix

## Metadata
| Key | Value |
| --- | --- |
| ID | TM-001 |
| CrossReference | [BC-001], [SA-001], [PP-001], [MIL-001], [MIL-002], [MIL-003], [MIL-004], [ADR-0001], [UCD-001], [US-001], [UC-001], [SSD-001] |

## Version History
| Date | Status | Author | Reviewer | Change | Commit |
| --- | --- | --- | --- | --- | --- |
| 2026-10-18 | Proposed | Jens Tirsvad Nielsen | S01 | Added ADR-0001 | [9761db7] |
| 2026-10-18 | Proposed | Jens Tirsvad Nielsen | S01 | Added UCD-001, US-001, UC-001, SSD-001 | [961271c] |
| 2026-11-16 | Accepted | Jens Tirsvad Nielsen | S01 (AI as stand-in) | Added MIL-004, the review records RC-016 to RC-019 and the wiki; set the reviewed rows of BC-001 and PP-001 and the domain of the changed rows to education; replaced the stale coverage note (autonomous, not independent) | [10c8d5e] |

---

## Purpose

Tracks backward/forward links between artifact instances so that the Business Case's
cross-artifact traceability success criterion is measurable. A row is added or
updated whenever an artifact instance is created or reviewed.

## Traceability Table

| Artifact Instance | Type | Language | Domain | Upstream (Backward Link) | Downstream (Forward Link) | Last Reviewed (RC-ID) |
| --- | --- | --- | --- | --- | --- | --- |
| [BC-001] | BC | en | education | - | [SA-001], [PP-001], [MIL-001], [MIL-002], [MIL-003], [MIL-004] | RC-016, RC-001 |
| [SA-001] | SA | en | it | [BC-001] | [PP-001] | RC-002 |
| [PP-001] | PP | en | education | [BC-001], [SA-001] | [MIL-001], [MIL-002], [MIL-003], [MIL-004] | RC-017 |
| [MIL-001] | MIL | en | it | [BC-001] | [MIL-002] | RC-003 |
| [MIL-002] | MIL | en | it | [BC-001], [MIL-001] | [MIL-003] | RC-004 |
| [MIL-003] | MIL | en | it | [BC-001], [MIL-002] | - | RC-005 |
| [MIL-004] | MIL | en | education | [BC-001], [PP-001], [MIL-003] | - | RC-018 |
| [UCD-001] | UCD | en | it | [SA-001], [BC-001] | [US-001], [UC-001] | RC-009 |
| [US-001] | US | en | it | [UCD-001], [BC-001] | [UC-001] | RC-010 |
| [UC-001] | UC | en | it | [UCD-001], [US-001], [MIL-002] | [SSD-001] | RC-011 |
| [SSD-001] | SSD | en | it | [UC-001] | - | RC-012 |
| [ADR-0001] | ADR | - | - | [BC-001], [MIL-001] | - | RC-006 |
| Wiki | Wiki | en, da, ms | education | [BC-001], [MIL-004] | - | RC-019 |

## Coverage Notes

[PP-001] was accepted without a QC checklist; it is reviewed against `QC-PP-001` for the first time in RC-017.
- The wiki (`docs/wiki/`) is documentation, not an artifact with an ID or a Language and Domain row; it has its own review record, RC-019.
- The project workflows `.gitea/workflows/publish-wiki.yml` and `sync-milestones.yml` that the foundation added were removed in pull request #28, when the repository moved to the shared workflows of the git host; RC-008 reviewed them while they existed. `.gitea/workflows/quality.yml` and `tests.yml` are still reviewed there.
- The domain of [BC-001], [PP-001], [MIL-004] and the wiki is `education` since [MIL-004]. The other documents keep the domain `it` they were accepted with; a change of their domain would need a new review of each (see the Open Issues of [PP-001]).
- [MIL-004] changes no source file, so the source code is not reviewed again.

---

[BC-001]: ../business-case.md
[SA-001]: ../stakeholder-analysis.md
[PP-001]: ../project-plan.md
[MIL-001]: ../milestones/mil-001-foundation.md
[MIL-002]: ../milestones/mil-002-core-features.md
[MIL-003]: ../milestones/mil-003-documentation.md
[ADR-0001]: ../adr/adr-0001-dependency-policy.md
[UCD-001]: ../use-case-diagram.md
[US-001]: ../user-stories.md
[UC-001]: ../uc-001/uc.md
[SSD-001]: ../uc-001/ssd.md
[9761db7]: https://git.tirsystem.com/Tirsvad-Udemy-100-days-of-code/036-stocknews/commit/9761db70f569899eecfe65a298a13184362ff19e
[961271c]: https://git.tirsystem.com/Tirsvad-Udemy-100-days-of-code/036-stocknews/commit/961271c056023d6de01cbe074263ab4ce7a6dd68
[MIL-004]: ../milestones/mil-004-framework-baseline.md
[10c8d5e]: https://git.tirsystem.com/Tirsvad-Udemy-100-days-of-code/036-stocknews/commit/10c8d5e95a6f5f8e623869f08793aeaba7565da1
