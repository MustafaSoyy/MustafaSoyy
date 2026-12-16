<h1 align="center">Mustafa Soy</h1>
<p align="center"><img src="https://skillicons.dev/icons?i=python,sqlite,dart,flutter,js,git&amp;perline=6" width="220" alt="Python, SQLite, Dart, Flutter, JavaScript and Git"></p>
<p align="center"><strong>Computer Engineering · Year 2 · KTO Karatay University</strong><br>Focused on mobile development, software quality, and practical systems engineering.<br><strong>Summer 2027</strong> · Seeking a software development or QA internship in Kayseri or Konya.</p>
<p align="center"><a href="https://mustafasoyy.github.io/Mustafa_Soy_CV.pdf"><strong>View CV</strong></a> &nbsp; · &nbsp; <a href="https://mustafasoyy.github.io/">Portfolio</a> &nbsp; · &nbsp; <a href="https://www.linkedin.com/in/mustafasoy/">LinkedIn</a></p>

> 🥉 **TEKNOFEST 2026 · 3rd in Türkiye** · [Pardus Bug Detection and Suggestion Competition](https://tto.karatay.edu.tr/new/teknofest-sahnesinde-kto-karatay-gururu.html)  
> I reported bugs, coordinated tasks and handled team communication for Anadolu Karataylıları in the Development category.

[**Engineering contribution record →**](CONTRIBUTIONS.md) · Competition responsibilities, documented fixes, issue/PR history and reproducible test evidence.

## Start here · Selected engineering work

| Focus | Project | Technical evidence |
| --- | --- | --- |
| Backend & concurrency | **[SlotLedger](https://github.com/MustafaSoyy/slotledger)** | [Opening finder & transaction flow](https://github.com/MustafaSoyy/slotledger#try-the-opening-finder) · [Current test runs](https://github.com/MustafaSoyy/slotledger/actions/workflows/test.yml) |
| Mobile development | **[Vakit Rehberi](https://github.com/MustafaSoyy/vakit-rehberi)** | [Debug APK & Dart tests](https://github.com/MustafaSoyy/vakit-rehberi/actions/runs/49919833792) · [Earlier emulator run](https://github.com/MustafaSoyy/vakit-rehberi/actions/runs/49569627084) |
| Algorithms | **[TourBench](https://mustafasoyy.github.io/tourbench/)** | [Source and tests](https://github.com/MustafaSoyy/tourbench) · 2-opt vs. exact Held–Karp |
| Software quality | **[SearchPars](https://github.com/MustafaSoyy/searchpars)** · team fork | [Regression fix and passing PR](https://github.com/MustafaSoyy/searchpars/pull/1) |
| Offline web applications | **[Pocket Ledger](https://github.com/MustafaSoyy/pocket-ledger)** | [Try the six-month chart](https://mustafasoyy.github.io/pocket-ledger/#demo) · [Offline Chrome test](https://github.com/MustafaSoyy/pocket-ledger/actions/runs/49920559314) |

### Reproduce a result

- **Scheduling** · [Open CoreQueue](https://mustafasoyy.github.io/corequeue/), choose a metric and apply the best Round Robin time slice from 20 simulations.
- **Booking conflicts** · [Run the concurrent booking tests](https://github.com/MustafaSoyy/slotledger/blob/main/test_ledger.py) to see what happens when two requests compete for one room.
- **Route quality** · [Inspect the exhaustive reference test](https://github.com/MustafaSoyy/tourbench/blob/main/engine.test.mjs) that checks the exact solver on small maps.
- **Data integrity** · [Review Pocket Ledger’s restore tests](https://github.com/MustafaSoyy/pocket-ledger/blob/main/model.test.js) for invalid backups and transaction fields.

## Interactive labs

Open a preview to run the demo in your browser.

<table><tr>
<td width="33%" valign="top"><a href="https://mustafasoyy.github.io/tourbench/"><img src="https://github.com/MustafaSoyy/MustafaSoyy/raw/refs/heads/main/tourbench.png" alt="TourBench preview" width="100%"><br><strong>TourBench ↗</strong></a><p>Compare 2-opt with the exact shortest tour for up to 14 stops.</p><a href="https://github.com/MustafaSoyy/tourbench">Code</a> · <a href="https://github.com/MustafaSoyy/tourbench/actions/workflows/test.yml">Tests</a></td>
<td width="33%" valign="top"><a href="https://mustafasoyy.github.io/corequeue/"><img src="https://github.com/MustafaSoyy/MustafaSoyy/raw/refs/heads/main/corequeue.png" alt="CoreQueue preview" width="100%"><br><strong>CoreQueue ↗</strong></a><p>Replay four CPU scheduling policies on the same workload.</p><a href="https://github.com/MustafaSoyy/corequeue">Code</a> · <a href="https://github.com/MustafaSoyy/corequeue/actions/workflows/test.yml">Tests</a></td>
<td width="33%" valign="top"><a href="https://mustafasoyy.github.io/pixelmill/"><img src="https://github.com/MustafaSoyy/MustafaSoyy/raw/refs/heads/main/pixelmill.png" alt="PixelMill preview" width="100%"><br><strong>PixelMill ↗</strong></a><p>Edit a photo locally and inspect its RGB histogram.</p><a href="https://github.com/MustafaSoyy/pixelmill">Code</a> · <a href="https://github.com/MustafaSoyy/pixelmill/actions/workflows/test.yml">Tests</a></td>
</tr></table>

## Backend & mobile

<p align="center"><a href="https://github.com/MustafaSoyy/slotledger"><img src="https://github.com/MustafaSoyy/MustafaSoyy/raw/refs/heads/main/booking.png" width="64.5%" alt="SlotLedger in Chrome showing a confirmed lab reservation"></a> &nbsp; <a href="https://github.com/MustafaSoyy/vakit-rehberi"><img src="https://github.com/MustafaSoyy/MustafaSoyy/raw/refs/heads/main/android.png" width="20%" alt="Vakit Rehberi home screen on Android 14"></a></p>

**[SlotLedger](https://github.com/MustafaSoyy/slotledger)** · Python / SQLite &nbsp; [![SlotLedger tests](https://github.com/MustafaSoyy/slotledger/actions/workflows/test.yml/badge.svg?branch=main)](https://github.com/MustafaSoyy/slotledger/actions/workflows/test.yml)

Eight clients try to book the same lab. The API uses a SQLite transaction to accept one booking and reject seven conflicts. [Concurrency test](https://github.com/MustafaSoyy/slotledger/blob/main/test_ledger.py) · [Chrome test](https://github.com/MustafaSoyy/slotledger/blob/main/check_ui.py)

**[Vakit Rehberi](https://github.com/MustafaSoyy/vakit-rehberi)** · Flutter / Dart &nbsp; [![Android build and Dart checks](https://github.com/MustafaSoyy/vakit-rehberi/actions/workflows/test.yml/badge.svg?branch=main)](https://github.com/MustafaSoyy/vakit-rehberi/actions/workflows/test.yml)

A classmate and I built a prayer schedule with reminders and Qibla direction. The [Android 14 emulator test](https://github.com/MustafaSoyy/vakit-rehberi/actions/runs/49569627084) verifies startup and navigation. Compass and reminder checks on physical devices are pending.

**[Pocket Ledger](https://github.com/MustafaSoyy/pocket-ledger)** · JavaScript / offline PWA · [![Pocket Ledger checks](https://github.com/MustafaSoyy/pocket-ledger/actions/workflows/publish.yml/badge.svg?branch=main)](https://github.com/MustafaSoyy/pocket-ledger/actions/workflows/publish.yml)

Turkish-language personal budgeting with exact integer-kuruş arithmetic, local storage, validated backups and CSV export. [Verified CI and deployment](https://github.com/MustafaSoyy/pocket-ledger/actions/runs/49920559314). Real Chrome and offline reload checks passed. Physical-device installation has not been verified.

## TEKNOFEST · Pardus team projects

Award-winning team work with Anadolu Karataylıları. My role focused on bug detection, project coordination and team communication. The repositories preserve upstream authorship and commit history; subsequent maintenance changes are tracked separately.

| Project | Purpose | Automated checks |
| --- | --- | --- |
| [PerformancePars](https://github.com/MustafaSoyy/performancepars) | Linux system performance monitoring · [Debian package](https://github.com/MustafaSoyy/performancepars/actions/runs/49835522612) | [![Quality checks](https://github.com/MustafaSoyy/performancepars/actions/workflows/quality.yml/badge.svg?branch=main)](https://github.com/MustafaSoyy/performancepars/actions/workflows/quality.yml) |
| [Pardus Cihazımı Bul](https://github.com/MustafaSoyy/parduscihazimibul) | Opt-in device location prototype | [![Quality checks](https://github.com/MustafaSoyy/parduscihazimibul/actions/workflows/quality.yml/badge.svg?branch=main)](https://github.com/MustafaSoyy/parduscihazimibul/actions/workflows/quality.yml) |
| [Pardus Yansıt](https://github.com/MustafaSoyy/pardusyansit) | Wireless display integration | [![Quality checks](https://github.com/MustafaSoyy/pardusyansit/actions/workflows/quality.yml/badge.svg?branch=main)](https://github.com/MustafaSoyy/pardusyansit/actions/workflows/quality.yml) |
| [SearchPars](https://github.com/MustafaSoyy/searchpars) | AI-assisted search | [![Quality checks](https://github.com/MustafaSoyy/searchpars/actions/workflows/quality.yml/badge.svg?branch=main)](https://github.com/MustafaSoyy/searchpars/actions/workflows/quality.yml) |
| [CommunicatePars](https://github.com/MustafaSoyy/communicatepars) | Cross-device integration | [![Quality checks](https://github.com/MustafaSoyy/communicatepars/actions/workflows/quality.yml/badge.svg?branch=main)](https://github.com/MustafaSoyy/communicatepars/actions/workflows/quality.yml) |
| [AsistanPars](https://github.com/MustafaSoyy/asistanpars) | Desktop personal assistant | [![Quality checks](https://github.com/MustafaSoyy/asistanpars/actions/workflows/quality.yml/badge.svg?branch=main)](https://github.com/MustafaSoyy/asistanpars/actions/workflows/quality.yml) |

Upstream authorship and team attribution are documented in the [contribution record](CONTRIBUTIONS.md).

## Planning & QA tools

| Open an app | Try this | Code |
| --- | --- | --- |
| **[Pathloom ↗](https://mustafasoyy.github.io/pathloom/)** | Extend a task and see when the project deadline shifts. | [Algorithm](https://github.com/MustafaSoyy/pathloom/blob/main/schedule.mjs) |
| **[Repro Note ↗](https://mustafasoyy.github.io/repro-note/)** | Load a sample bug and export a Markdown issue report. | [Source](https://github.com/MustafaSoyy/repro-note) |

<details>
<summary><strong>Project archive · CLI tools, data validation and web apps</strong></summary>

- [Log Report](https://github.com/MustafaSoyy/log-report) streams JSON and text logs, calculates error rates and sets CI exit codes. [Test runs](https://github.com/MustafaSoyy/log-report/actions)
- [Response Diff](https://github.com/MustafaSoyy/response-diff) detects missing fields and type changes in JSON samples.
- [Table Check](https://github.com/MustafaSoyy/table-check) flags duplicate keys, malformed rows and invalid dates before CSV import.
- [Task Desk](https://mustafasoyy.github.io/tasks.html) saves tasks locally with IndexedDB.
- [City Forecast](https://mustafasoyy.github.io/weather.html) displays five-day forecasts from Open-Meteo.


</details>

<details>
<summary><strong>IBM certificates · Coursera</strong></summary>

- [Introduction to Cloud Computing](https://www.coursera.org/account/accomplishments/records/3UYB94OGTFPO)
- [Getting Started with Git and GitHub](https://www.coursera.org/account/accomplishments/records/BU41I84TUZ58)
- [Introduction to Web Development with HTML, CSS, JavaScript](https://www.coursera.org/account/accomplishments/records/TUQBOP5AIQ6I)

</details>

**[Manual verification plan](MANUAL-TEST-PLAN.md)** · Physical-device acceptance checks, with results recorded only after testing.
