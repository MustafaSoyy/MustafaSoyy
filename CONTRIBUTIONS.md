# Engineering contribution record

## TEKNOFEST 2026 — Anadolu Karataylıları

**Result:** third place in Türkiye, Pardus Bug Detection and Suggestion Competition, Development category. [University announcement](https://tto.karatay.edu.tr/new/teknofest-sahnesinde-kto-karatay-gururu.html).

Mustafa Soy's stated competition responsibilities: bug detection, task/project coordination and team communication. The six Pardus repositories are shared team work, preserved as GitHub forks of [techasl7585](https://github.com/techasl7585). This record does not attribute upstream commits to Mustafa or claim sole authorship. Original competition bug reports or task records should be linked here only once available and verified.

## Post-competition maintenance — December 2026

The following changes were implemented with AI assistance at Mustafa's request. They are separate from the original competition work. Links point to actual commits and automated checks, not estimates of personal coding time.

| Repository | Change | Evidence |
| --- | --- | --- |
| Pardus Cihazımı Bul | Explicit boolean consent and regression test | [Fix](https://github.com/MustafaSoyy/parduscihazimibul/commit/fd5dfce09a008cda6db29dcc4bfd91c5829ece43), [test](https://github.com/MustafaSoyy/parduscihazimibul/commit/d39050c0f0147f99afe1939d1bea79fa892c94ba), [CI](https://github.com/MustafaSoyy/parduscihazimibul/actions/runs/49830082616) |
| Pardus Yansıt | Check each shell script separately | [Fix](https://github.com/MustafaSoyy/pardusyansit/commit/fa6af85d601baf3aebf8e17e60444f5f5a86aabe), [CI](https://github.com/MustafaSoyy/pardusyansit/actions/runs/49830218678) |
| SearchPars | Bound web response size; preserve encoded result URLs | [Fix](https://github.com/MustafaSoyy/searchpars/commit/ab40f0e13efc732ed81ba9e6bd743e9c55e9675a), [CI](https://github.com/MustafaSoyy/searchpars/actions/runs/49830095936), [follow-up PR](https://github.com/MustafaSoyy/searchpars/pull/1) |
| AsistanPars | Handle unavailable storage and synchronous asynchronous-operation failures | [Fix](https://github.com/MustafaSoyy/asistanpars/commit/178fc90702508dfe9f2b29491c0f05aac8093277), [CI](https://github.com/MustafaSoyy/asistanpars/actions/runs/49830103114) |
| CommunicatePars | Restrict device-control routes to loopback; document remaining LAN risk | [Fix](https://github.com/MustafaSoyy/communicatepars/commit/d5c578d0200e4e5286db83770d790ca9c40a9193), [CI](https://github.com/MustafaSoyy/communicatepars/actions/runs/49830217223) |
| PerformancePars | Add Linux quality checks and treat informational framework deprecations as non-fatal | [Workflow fix](https://github.com/MustafaSoyy/performancepars/commit/fc5c13cb6678ecb29aa51110fc95dd480e1e3a4a), [CI](https://github.com/MustafaSoyy/performancepars/actions/runs/49831771819) |
| SlotLedger | Reject ambiguous duplicate JSON keys before reserving a slot | [Issue](https://github.com/MustafaSoyy/slotledger/issues/1), [PR](https://github.com/MustafaSoyy/slotledger/pull/2), [Studio follow-up PR](https://github.com/MustafaSoyy/slotledger/pull/4), [passing CI](https://github.com/MustafaSoyy/slotledger/actions/runs/49833490213) |
| Pocket Ledger | Restore source package, run automated tests and deploy | [Workflow](https://github.com/MustafaSoyy/pocket-ledger/actions/runs/49832000607) |

## Additional verified quality results

- PerformancePars: [verified Debian build, package metadata and checksum artifact](https://github.com/MustafaSoyy/performancepars/actions/runs/49835522612).
- SlotLedger: [11 tests, 84% combined statement/branch coverage, Chrome integration and coverage artifacts](https://github.com/MustafaSoyy/slotledger/actions/runs/49835679039).
- Pocket Ledger: [32 tests, actual Chrome mobile-viewport smoke test, offline reload and Pages deployment](https://github.com/MustafaSoyy/pocket-ledger/actions/runs/49837036304).

## Development timeline and provenance

| Period | Milestone | Repository evidence |
| --- | --- | --- |
| July 2026 | Original Pardus team repository development (upstream history, not personal commit credit) | [CommunicatePars history](https://github.com/MustafaSoyy/communicatepars/commits/main/) |
| 13 December 2026 | Git/GitHub coursework repository | [Initial commit](https://github.com/MustafaSoyy/simple-interest-calculator/commit/d18e22a9de1e13eaee34bee506ef74ffb00404a1) |
| 14–15 December 2026 | Vakit Rehberi publication and validation; portfolio and software utilities | [Mobile commit history](https://github.com/MustafaSoyy/vakit-rehberi/commits/main/) |
| 15 December 2026 | SlotLedger and TourBench repository creation | [SlotLedger initial commit](https://github.com/MustafaSoyy/slotledger/commit/bdf5630492cb1d9e5c12d861371c987ba3d68db0), [TourBench initial commit](https://github.com/MustafaSoyy/tourbench/commit/7cd3a9c1f2182f17c123617cea47e7d6dd7a6a26) |
| 16 December 2026 | AI-assisted maintenance, regression fixes, CI, coverage and browser verification | [SlotLedger PR history](https://github.com/MustafaSoyy/slotledger/pulls?q=is%3Apr+is%3Aclosed), [Pocket Ledger checks](https://github.com/MustafaSoyy/pocket-ledger/actions/runs/49837036304) |

Commit authorship metadata alone does not establish independent implementation. The timeline dates are actual repository records, not the start date of any offline work or an estimate of individual coding effort.

### Next owner-run verification

[Physical Android acceptance issue](https://github.com/MustafaSoyy/vakit-rehberi/issues/1): record real device observations, reproduce defects, and submit a reviewed fix if needed. Keep personal implementation, AI-assisted work and team work distinguishable.

## Verification limits

Automated analysis, unit tests and builds do not establish physical-device compatibility. Real Pardus hardware and Android/iOS installation checks remain to be recorded by a person. No artificial contribution history, invented reviews or unverified personal claims are included.
