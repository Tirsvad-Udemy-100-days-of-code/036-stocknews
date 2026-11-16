# Review Record: PP-001 against QC-PP-001

## Metadata
| Key | Value |
| --- | --- |
| ID | RC-017 |
| CrossReference | [PP-001], [QC-PP-001], [QC-LANG-001] |

## Version History
| Date | Status | Author | Reviewer | Change | Commit |
| --- | --- | --- | --- | --- | --- |
| 2026-11-16 | Accepted | Jens Tirsvad Nielsen | AI as stand-in for S01 | Initial review record; verdict Go (autonomous, not independent) | [10c8d5e] |

---

## Artifact Under Review

- Instance reviewed: [PP-001]
- Checklist used: [QC-PP-001] and [QC-LANG-001]
- Scope: full review
- Language and domain: en / education
- Language reviewer: none (the stand-in reads English and knows the education domain)
- Mode: autonomous, not independent (AI as stand-in for S01)

## Checklist Results

| # | Criterion | Status | Evidence/Notes |
| --- | --- | --- | --- |
| 1 | The plan states its start date, end date and the constraint it must fit | Pass | Planning Assumptions give the start date 2026-10-18, the end of the first three gateways (2026-10-23, the three days of the Business Case) and the window 2026-11-16 to 2026-11-23 of the baseline; the Business Case constraints give the three days and the window of the baseline. |
| 2 | Every milestone or gateway is listed once with its document, decision date and owner | Pass | The Gateway Schedule lists the four gateways once each with document, decision date and owner; every document exists, including MIL-004. |
| 3 | Every decision date lies inside the plan's window and is consistent with the dates in the linked `MIL-*` document | Pass | The decision dates of MIL-001, MIL-002 and MIL-003 equal the Target Dates of their milestone documents (read for this review: 2026-10-19, 2026-10-21 and 2026-10-23) and lie in the window of the Business Case; MIL-004 decides on 2026-11-23, which is its Target Date and the end of the window that the Business Case sets for the baseline. |
| 4 | Every in-scope item of the Business Case is delivered at a named gateway (scope coverage) | Pass | Scope Coverage maps every In Scope item of BC-001 to a gateway; a row for the settings read from the environment and a row for the baseline item were added in this change. |
| 5 | Dependencies between gateways are stated, acyclic and consistent with the schedule order | Pass | Dependencies state the chain Foundation, Core features, Documentation, Framework baseline; it is acyclic and agrees with the order of the dates. |
| 6 | The plan states what happens to later gateways and to the end date when a gateway is No-Go | Pass | Dependencies state that a No-Go moves every later date, that S01 decides the new dates and that a No-Go on MIL-004 leaves the program and the earlier gateways as they are. |
| 7 | Owners, reviewers and escalation roles use Stakeholder Analysis IDs and match the governance RACI | Pass | Owner S01 is a stakeholder ID of SA-001. The project has no governance document, so there is no RACI to contradict; no invented role names are used. |
| 8 | Planning assumptions are listed with their source, and a changed baseline is recorded with its reason | Pass | The planning assumptions are the constraints of the Business Case (three days, one pull request per milestone, the baseline window) or decisions of S01 that the plan states; the added baseline gateway is recorded with its reason. |
| 9 | Plan risks are listed with impact and a mitigation, and trace to Business Case risks where they come from there | Pass | Plan Risks give impact and mitigation for each of the three risks; the CI risk of MIL-004 traces to success criterion 6 of BC-001; the other two are risks of the plan itself and say so. |
| 10 | Open issues are listed, and none contradicts a statement elsewhere in the plan | Pass | Open Issues list the two earlier workflow issues and say in a third entry that both are superseded, the earlier lack of a checklist and the domain of the unchanged documents; no remaining statement contradicts another. |
| 11 | Each gateway's main deliverable is stated and matches the deliverable of its `MIL-*` document | Pass | The main deliverable of MIL-004 names the same items as its Deliverable section; the rows of MIL-001 to MIL-003 match their milestone documents (read for this review). |
| 12 | Gateways that deliver user stories name them, and those that do not say why | Pass | The Stories column names UC-001 for the core features and says `none (technical tasks)` for the other gateways. |
| 13 | The schedule view (table, Gantt) and the dependency view agree with each other | Pass | The Gantt bars use the dates of the schedule table and the dependency line is the same chain as the schedule order. |
| 14 | Each gateway is linked to its issue-tracker milestone, or marked as not yet synced | Pass | Each gateway links its milestone on the git host (213, 214 and 215 exist; the milestone of MIL-004 is linked after the sync). |
| 15 | The plan is a singleton: one Project Plan per project, changes recorded in Version History | Pass | PP-001 is the only Project Plan; its Version History records each change in its own row and only the latest row is Accepted. |

## Language and Domain Results

| # | Criterion | Status | Evidence/Notes |
| --- | --- | --- | --- |
| 1 | The Metadata table has a `Language` row and a `Domain` row, and neither is a placeholder | Pass | The Metadata table has `Language | en` and `Domain | education`; neither is a placeholder. |
| 2 | `Language` is a BCP 47 code and `Domain` is a value from the registry's domain list | Pass | `en` is a BCP 47 code and `education` is a row of the domain list of docs/artifact-registry.md. |
| 3 | The content (prose and table cells) is written in the stated language | Pass | The prose and the table cells are English; only file names, commands and IDs are code. |
| 4 | The register matches the one the registry gives for the artifact type | Pass | The registry gives the register `IT Executive English` for this type; the text is written for that reader. |
| 5 | Domain terms are the PO terms of the domain's dictionary, with no synonyms | Pass | No Domain Dictionary exists in this project, so there is no list of PO terms to compare with. The terms exercise, course, coursist, stock and news alert are used in one meaning each in the added text, found by reading. |
| 6 | Metadata keys, section headings, IDs and statuses are in English | Pass | Metadata keys, section headings, IDs and statuses are the framework's English ones. |
| 7 | No translated twin (`<name>.<language>.md`) exists beside the document | Pass | No file `<name>.<language>.md` exists beside the document. |
| 8 | A change of language or domain since the previous accepted version has a Version History row and was reviewed again | Pass | The `Domain` row changed from `it` to `education` in this version (the language `en` is unchanged). The Version History row records the change and this review covers it. |
| 9 | A reviewer competent in the domain, and in the language, has confirmed that the domain terms are used correctly | Pass | The stand-in reads English and knows the education domain and checked the terms; the check is autonomous and not independent. |
| 10 | Abbreviations are spelled out on first use, in the stated language | Fail | Some abbreviations of the earlier text (API, ADR, HTML, PEP, UI, FURPS+ and similar) are not spelled out at first use; the abbreviations added in this change are. Optional, deferred. |

## Overall Verdict

Go — every Mandatory criterion of QC-PP-001 and QC-LANG-001 passes; the domain of the unchanged documents and the superseded workflow issues are recorded as Open Issues. The plan is reviewed against its checklist for the first time. Review of the whole document after the edits of this change.

## Action Items

| Action | Owner | Due |
| --- | --- | --- |
| Criterion LANG 10 (Optional) failed: Abbreviations are spelled out on first use, in the stated language; fix or accept the deferral | S01 | 2026-11-23 |

---

[PP-001]: ../../project-plan.md
[QC-PP-001]: ../../../framework/qc/artifacts/qc-project-plan.md
[QC-LANG-001]: ../../../framework/qc/artifacts/qc-language-domain.md
[10c8d5e]: https://git.tirsystem.com/Tirsvad-Udemy-100-days-of-code/036-stocknews/commit/10c8d5e95a6f5f8e623869f08793aeaba7565da1
