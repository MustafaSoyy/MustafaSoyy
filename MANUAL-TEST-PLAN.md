# Manual verification plan

Record actual results, device model, OS version, commit SHA, date and evidence. Do not mark any item passed without running it.

| Project | Manual acceptance scenario | Status |
| --- | --- | --- |
| Vakit Rehberi | Android device: permission prompts, compass direction, scheduled reminder | Not run |
| PerformancePars | Pardus 25: CPU/memory readings, absent GPU sensor handling, application shutdown | Not run |
| Pardus Cihazımı Bul | Location disabled by default; authorized test device opts in and revokes consent | Not run |
| Pardus Yansıt | Connect and disconnect an authorized wireless display; verify clean uninstall | Not run |
| SearchPars | Local model setup, encoded search result links, offline behavior | Not run |
| CommunicatePars | Authorized device pairing, trusted LAN file transfer, remote control route denied to non-loopback clients | Not run |
| AsistanPars | Notes persist across restart; alarm delivery; unavailable storage handling | Not run |
| Pocket Ledger | Install on Android/iOS; offline start; backup/export/import with synthetic data | Not run |

Use only your own test devices and dummy data. Do not include private location, credentials or financial records in public evidence.

For each case, record expected versus actual behavior, pass/fail, reproduction steps and link a real issue if there is a defect. Automated CI is separate from these physical-device checks.
