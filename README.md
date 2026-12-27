# ScamCheck

Community-powered real-time online payment scam checker and reporter for Android. Verify **UPI IDs**, **phone numbers**, and **bank account numbers** before you pay, inspect reported scammers, and help protect others by reporting fraud.

[![Download APK](https://img.shields.io/badge/Download-ScamCheck%20v1.0%20APK%20(27%20MB)-brightgreen?style=for-the-badge&logo=android)](https://github.com/PP-90/ScamCheck/raw/main/ScamCheck-release.apk)
[![Google Play](https://img.shields.io/badge/Google%20Play-Coming%20Soon-414141?style=for-the-badge&logo=google-play&logoColor=white)](#download)
[![Latest Release](https://img.shields.io/github/v/release/PP-90/ScamCheck?style=for-the-badge)](https://github.com/PP-90/ScamCheck/releases/latest)
[![Platform](https://img.shields.io/badge/Android-7.0%2B%20(API%2024)-3DDC84?style=for-the-badge&logo=android&logoColor=white)](https://github.com/PP-90/ScamCheck/releases/latest)

---

## Download

> **Google Play Store — Coming Soon!** Until the Play Store listing goes live, you can download and install the official signed APK directly below.

| File | Version | Size | Android |
| --- | --- | --- | --- |
| **[ScamCheck-release.apk](https://github.com/PP-90/ScamCheck/raw/main/ScamCheck-release.apk)** | `v1.0` (`versionCode 1`) | ~27 MB (`27,630,331` bytes) | Android 7.0+ (API 24+) |

**Package Name:** `com.witer.scamcheck.app`

### Verify APK Integrity (SHA-256)

```text
c1f41eaaa00e69c20e36b3f1d8e508990ea68fad405ebf192aaea38cbc2ad59d
```

---

## Help Build the Database — Report a Scam

> **ScamCheck is only as strong as its community.** Because this is a new release, the database is still growing — **every real report you submit makes ScamCheck more useful for everyone.** Even one verified report can stop the next person from paying a scammer.

If you have encountered an online payment scam (or even a suspicious UPI ID / phone number / bank account with proof), please report it inside the app:

### How to Report a Scam

1. Open **ScamCheck** and tap the **`Report`** button (on the **Check** or **Top** tab).
2. **Sign in with Google** *(required only for reporting, confirming scams, or saving a watchlist — checking IDs works without sign-in)*.
3. Fill in the scam details:
   - **Identifier** (`UPI ID`, `Phone`, or `Bank A/C`) and optional scammer/seller name
   - **Platform** (`Telegram`, `Instagram`, `WhatsApp`, `OLX / Market`, `Website`, `Facebook`, `Phone Call`, `Other`)
   - **Category** (`Paid, Not Delivered`, `Fake Seller / Store`, `Investment / Crypto`, `Job / Task Scam`, `Loan / KYC Fraud`, `Ticket / Booking`, `Other Fraud`)
   - **Amount Lost** and a short explanation *(min. 10 characters)*
   - **UTR / Reference Number** *(optional)*
4. Attach **2 to 4 Reference Images** (payment proof or chat screenshots — **minimum 2 required**, 3rd & 4th optional).
   > These images are visible to everyone in **Scammer Details** — hide or crop out your own sensitive personal details (like your bank balance or home address) before uploading.
5. *(Optional)* Turn on **`Post Anonymously`** if you want to hide your display name.
6. Submit — your report is added to the live database so others can see the warning before paying.

### Other Ways to Help

- **Confirm existing reports:** If you spot a scammer you have also dealt with, open their details and confirm the report — multiple independent reports raise the risk badge (`Reported` → `High Risk` → `Critical Risk`).
- **Share ScamCheck:** The more people use and report on ScamCheck, the bigger and more reliable the fraud database becomes.
- **Keep reports genuine:** Only report real fraud with honest evidence — do not submit fake reports or personal disputes.

---

## Key Features

- **Check Before You Pay** — Search **UPI IDs**, **phone numbers**, and **bank account numbers** in real time before sending money. Legacy reports for Telegram, Instagram, WhatsApp, websites, and other IDs are also viewable.
- **Payment QR Scanner** — Scan a payment QR code with your camera or pick a QR image from your gallery to check the payee identifier before paying.
- **Report Fraud with Evidence** — Submit scam reports with **2 to 4 evidence screenshots/photos**, scam platform (`Telegram`, `Instagram`, `WhatsApp`, `OLX / Market`, `Website`, `Facebook`, `Phone Call`, `Other`), category (`Paid, Not Delivered`, `Fake Seller / Store`, `Investment / Crypto`, `Job / Task Scam`, `Loan / KYC Fraud`, `Ticket / Booking`, `Other Fraud`), amount lost, and optional **Anonymous Posting**.
- **Community Verification & Watchlist** — Confirm scams you have encountered, save suspicious IDs to your personal watchlist, and manage your submitted reports.
- **Top Scammers & Trends** — Browse the most-reported scammers with risk levels (`Reported`, `High Risk`, `Critical Risk`) and view trend breakdowns by platform and category.
- **Push Alerts & In-App Inbox** — Receive real-time scam alerts with configurable notification preferences (`Push Alerts`, `Auto Alerts`, `High Priority Only`).
- **Light, Dark & System Themes** — Follows your preference or device theme automatically.
- **Guest Friendly** — Searching and viewing reports works without signing in. Google Sign-In is only needed to submit reports, confirm alerts, or manage a watchlist.

---

## How to Install

1. Download **`ScamCheck-release.apk`** using the [direct APK link](https://github.com/PP-90/ScamCheck/raw/main/ScamCheck-release.apk).
2. Open the downloaded file on your Android device.
3. If prompted, allow **Install unknown apps** for your browser or file manager.
4. Tap **Install**, then open **ScamCheck**.

> If you previously installed a debug build of ScamCheck, uninstall it first before installing the signed release APK.

---

## Permissions

| Permission | Purpose |
| --- | --- |
| `INTERNET` / `ACCESS_NETWORK_STATE` | Real-time scam checks, report submissions, and alert sync |
| `CAMERA` *(optional)* | Scan payment QR codes and capture evidence photos |
| `POST_NOTIFICATIONS` *(optional)* | Deliver push alerts for scam warnings |

---

## Disclaimer

ScamCheck displays community-submitted reports to help users make safer payment decisions. Always verify details independently before transferring money.

This app is **not** a law enforcement portal or government service. If you have been a victim of online financial fraud in India, report it immediately via the National Cyber Crime Helpline (**1930**) or [cybercrime.gov.in](https://cybercrime.gov.in).

---

## Notes

- This repository is used for **official APK release distribution** only; the application source code is kept private.
- ScamCheck contains ads to help cover hosting and maintenance costs.
- Found a bug or issue with the app? Please open an issue on the [Issues tab](https://github.com/PP-90/ScamCheck/issues).
