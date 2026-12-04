# Interlink Bridge — Public Research Infrastructure v1.0.0

Milestone record | 2026-12-04

## Scope

- [Research homepage](https://interlink-bridge.github.io/)
- [Public Research Atlas](https://interlink-bridge.github.io/research.html)
- Bilingual static directory, 47 DOI records (45 current entries and two historical versions).
- Search of titles, identifiers and summaries; area/type filters, sorting, reset, version archive.
- Machine-readable publications.json and sitemap. No embedded analytics or external runtime scripts.

## Acceptance evidence

Tested site commit: `342f6deae5c61a09407cfe79295f077362d656be`
Pages deployment: [47361772364](https://github.com/interlink-Bridge/interlink-bridge.github.io/actions/runs/47361772364) — success observed.
Browser readback: 47/47 distinct DOI identifiers match the published JSON register; no missing or extra identifiers.

Operator-reported live interactive acceptance: 9/9 PASS, 2026-12-04.
The operator explicitly confirmed all nine checks. The assistant observed the live page and register correspondence, not the interactive test execution.

| Check | Expected outcome | Operator report |
| --- | --- | --- |
| DOI search 24826401 | 1 | PASS |
| Mathematics filter | 6 | PASS |
| Mathematics plus Preprint | 5 | PASS |
| Reset | 47 | PASS |
| Software filter | 7 | PASS |
| Oldest sorting | Oldest current entry first | PASS |
| DE/EN switch | Language changes | PASS |
| Non-matching search zzz999 | 0 | PASS |
| Final reset | 47 | PASS |

## Inventory boundary

All 49 entries in the Open-filtered dashboard snapshot were screened. Two drafts and two records with conflicting circulation notices were excluded; two additional historical open versions were included. Restricted records are excluded. Open access does not imply peer review, conformity, patent rights or unrestricted reuse. DOI resolution and document-level license verification were not independently tested for every record. PDF full-text search is outside scope.

The milestone concerns the directory infrastructure, not certification or production admission of linked research or software. Existing research releases and protected implementation assets remain unchanged. Google verification and sitemap submission were operator-confirmed; indexing is not established by this record.

## Release boundary

This documentation-only commit records acceptance of the tested site commit above. The functional website and publication register are unchanged. No new license is granted. The intended release tag is v1.0.0, subject to creation and readback.
