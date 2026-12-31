# Azaz LifeOS

A lightweight, mobile-first, offline-first personal timetable and task tracker PWA.

## Install on Android
1. Enable GitHub Pages for this repository: Settings → Pages → Deploy from a branch → main → /(root) → Save.
2. Wait for the Pages URL to become available.
3. Open the HTTPS Pages URL in Chrome on your Android phone.
4. Chrome menu → Install app / Add to Home screen.
5. Open the app and tap **Enable reminders**.

## Features
- Starter timetable for study, prayer, Quran, English, C++, ISSB, projects, cricket and sleep.
- Add tasks and mark them DONE.
- Quick DONE command (e.g. DONE C++ or DONE ENGLISH).
- Daily progress and 60-day challenge counter.
- English and C++ learning roadmap; ISSB weekly plan.
- Local browser storage; export and restore JSON backup.
- Service worker for basic offline caching.

## Notification limitation
This is a PWA, not an APK. Web notifications are checked while the app is active and cannot be guaranteed at exact times after Android fully suspends or closes the browser. Reliable background alarms require a native Android wrapper (for example Capacitor) with native local notifications.

## Privacy and cost
No login, cloud database, paid API or subscription is required. Task data stays in local browser storage on this device. Export backups regularly.
