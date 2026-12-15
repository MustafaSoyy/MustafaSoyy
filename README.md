# Mustafa Soy

**Computer Engineering · KTO Karatay University**  
[Portfolio](https://mustafasoyy.github.io/) · [CV (PDF)](https://mustafasoyy.github.io/Mustafa_Soy_CV.pdf) · [LinkedIn](https://www.linkedin.com/in/mustafasoy/)

I’m a second-year student looking for a **summer 2027 software development or QA internship in Kayseri or Konya, Türkiye**. I build Python services and test how software handles retries, unexpected data and concurrent requests.

### 🥉 TEKNOFEST 2026 · 3rd place in Türkiye

My team, **Anadolu Karataylıları**, placed third in the Development category of the [Pardus Bug Detection and Suggestion Competition](https://tto.karatay.edu.tr/new/teknofest-sahnesinde-kto-karatay-gururu.html). I identified bugs in Pardus, coordinated tasks and handled team communication.

## Selected work

**[Try Repro Note](https://mustafasoyy.github.io/repro-note/)** · Choose **Load example** to turn a filter reset into a reproducible bug report.  
**[Try Pathloom](https://mustafasoyy.github.io/pathloom/)** · Change Interface from 4 to 7 days. One day of slack absorbs part of the change, so delivery moves from day 13 to day 15.

<table>
<tr><th width="74%">SlotLedger · Python &amp; SQLite</th><th>Vakit Rehberi · Flutter</th></tr>
<tr><td align="center"><a href="https://github.com/MustafaSoyy/slotledger"><img src="https://github.com/MustafaSoyy/MustafaSoyy/raw/refs/heads/main/booking.png" width="490" alt="SlotLedger in Chrome showing a confirmed one-hour lab reservation"></a></td><td align="center"><a href="https://github.com/MustafaSoyy/vakit-rehberi"><img src="https://github.com/MustafaSoyy/MustafaSoyy/raw/refs/heads/main/android.png" width="152" alt="Vakit Rehberi home screen with six daily times in Istanbul on Android 14"></a></td></tr>
</table>

### [SlotLedger](https://github.com/MustafaSoyy/slotledger) · Preventing double bookings

What happens when eight clients reserve the same room at once? The API takes a SQLite write lock before checking availability. The [concurrency test](https://github.com/MustafaSoyy/slotledger/blob/main/test_ledger.py) checks for one successful booking, seven conflicts and one stored record. The [Chrome test](https://github.com/MustafaSoyy/slotledger/blob/main/check_ui.py) covers the booking and cancellation flow.

[![SlotLedger tests](https://github.com/MustafaSoyy/slotledger/actions/workflows/test.yml/badge.svg?branch=main)](https://github.com/MustafaSoyy/slotledger/actions/workflows/test.yml)

### [Vakit Rehberi](https://github.com/MustafaSoyy/vakit-rehberi) · Android app for prayer times

A classmate and I are building this app with Flutter. The [Android 14 emulator test](https://github.com/MustafaSoyy/vakit-rehberi/actions/runs/49569627084) installs the debug APK and checks the navigation tabs. Physical-device testing for the compass and reminder delivery is still pending.

[![Android build and Dart checks](https://github.com/MustafaSoyy/vakit-rehberi/actions/workflows/test.yml/badge.svg?branch=main)](https://github.com/MustafaSoyy/vakit-rehberi/actions/workflows/test.yml)

### Developer tools

| Project | What to inspect | Links |
| --- | --- | --- |
| **Pathloom** | A forward and reverse pass calculates which tasks affect the deadline. | [Algorithm](https://github.com/MustafaSoyy/pathloom/blob/main/schedule.mjs) · [![Pathloom tests](https://github.com/MustafaSoyy/pathloom/actions/workflows/test.yml/badge.svg?branch=main)](https://github.com/MustafaSoyy/pathloom/actions/workflows/test.yml) |
| **Repro Note** · JavaScript | Checks for missing details and identical outcomes. Exports Markdown with severity counts while keeping raw logs out of the report. | [Live demo](https://mustafasoyy.github.io/repro-note/) · [Source](https://github.com/MustafaSoyy/repro-note) |
| **Log Report** · Python | Streams text and JSON logs, calculates error rates and returns exit codes for CI. Nine automated tests cover parsing and CLI behavior. | [Source](https://github.com/MustafaSoyy/log-report) · [Test runs](https://github.com/MustafaSoyy/log-report/actions) |

### Data quality tools

[Response Diff](https://github.com/MustafaSoyy/response-diff) compares JSON samples for missing fields and type changes. [Table Check](https://github.com/MustafaSoyy/table-check) flags duplicate keys, invalid dates and malformed rows before CSV import. Both include runnable examples and regression tests.

### More browser projects

[Task Desk](https://mustafasoyy.github.io/tasks.html) saves tasks locally with IndexedDB. [City Forecast](https://mustafasoyy.github.io/weather.html) displays five-day forecasts from Open-Meteo.

Tried a demo? Share what worked or where you got stuck in [Pathloom](https://github.com/MustafaSoyy/pathloom/issues/new?template=feedback.yml) or [Repro Note](https://github.com/MustafaSoyy/repro-note/issues/new?template=feedback.yml). Feedback is public, so please use sample data.

## Languages and tools

![Python, SQLite, C, Dart, Flutter, Git, Bash, HTML, CSS and JavaScript](https://skillicons.dev/icons?i=python,sqlite,c,dart,flutter,git,bash,html,css,js&perline=10)

## IBM certificates · Coursera

- [Introduction to Cloud Computing](https://www.coursera.org/account/accomplishments/records/3UYB94OGTFPO)
- [Getting Started with Git and GitHub](https://www.coursera.org/account/accomplishments/records/BU41I84TUZ58)
- [Introduction to Web Development with HTML, CSS, JavaScript](https://www.coursera.org/account/accomplishments/records/TUQBOP5AIQ6I)
