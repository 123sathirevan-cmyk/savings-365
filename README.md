# 5 Lakh Savings Challenge

An offline-first savings tracker for a ₹5,00,000 goal.

## Features
- Four savings methods: ₹50 daily, ₹100 daily, ₹500 weekly, and flexible amount.
- Record savings by date and account (Slice, SBI, Cash, other bank).
- Record bank interest, view progress and history, delete incorrect entries.
- CSV export and JSON backup/restore.
- Daily local notification reminder with a user-selectable time (default 7:00 PM).
- Android launcher icon generated from the included SVG source.

## Build
GitHub Actions builds a debug APK on every push to main and allows manual builds. Download the APK from the workflow run's Artifacts section.

The app stores entries locally on the device and does not connect to banks or verify bank balances. The first APK is a debug/test build, not a Play Store release.