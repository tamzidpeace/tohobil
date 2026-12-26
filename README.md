# Tohobil (তহবিল)

**নিজের খরচের হিসাব থাকুক নিজের ফোনেই — বাংলা ও ইংরেজিতে ব্যক্তিগত আয়-ব্যয়, বাজেট, ঋণ ও বাজারের হিসাব।**

**Tohobil** is a bilingual (বাংলা / English), local-first personal expense tracker tailored for everyday South-Asian finance — **BDT (৳)** by default, lakh/crore formatting, and optional Bengali numerals.

> **Current release:** Beta (`v0.2.0-beta.1`) — ready for everyday use while features continue to be refined ahead of a stable Play Store release.

## Use or Download

| Option | Link | Best For |
| --- | --- | --- |
| **Android App (APK)** | [Download Latest Beta APK](https://github.com/tamzidpeace/tohobil/releases/latest/download/tohobil-android.apk) | Full native experience — SQLite storage, voice entry, exact reminders & optional cloud sync |
| **Web App (PWA)** | [Open Web App](https://tamzidpeace.github.io/tohobil/app/) | Instant offline use on any phone or desktop browser — 100% local in your browser |
| **Website (বাংলা)** | https://tamzidpeace.github.io/tohobil/ | Overview & setup guide in Bangla |
| **Website (English)** | https://tamzidpeace.github.io/tohobil/en/ | Overview & setup guide in English |

## Key Features

- **Fast expense & income entry** with built-in calculator numpad
- **Monthly & category budgets** with pace indicators and end-of-month forecasts
- **Recurring bills & reminders** so regular payments are never missed
- **Shopping list & loans/debt ledger** to track what you owe and what others owe you
- **Monthly reports & JSON backup/restore** so your data stays portable

## Android App vs. Web App (PWA)

| Feature | Android App (APK) | Web App (PWA) |
| --- | :---: | :---: |
| Works 100% offline, no account required | Yes | Yes |
| Quick entry, calculator, budgets, loans, shopping, reports | Yes | Yes |
| JSON export & import backup | Yes | Yes |
| Voice expense entry (speech-to-text) | Yes | No |
| Exact daily reminder alarms | Yes | No |
| Optional Firebase cloud sync across devices | Yes | Local browser storage only |

## Installing the Android APK (Beta)

1. Download **`tohobil-android.apk`** from the [Latest Release](https://github.com/tamzidpeace/tohobil/releases/latest).
2. Open the downloaded file on your Android phone.
3. Allow installing apps from your browser/files app if Android prompts you.
4. Start tracking immediately — no account or internet required.

## Privacy

- No ads, no tracking, no bank-account scraping.
- The Web App keeps all entries inside your browser's IndexedDB.
- The Android App stores data locally in SQLite; cloud sync only runs if you explicitly sign in.

## About This Repository

This public repository hosts the **compiled static files** of the Tohobil website and PWA (served via GitHub Pages from `gh-pages`) along with **public Android APK releases**. Application source code is maintained in a private repository and deployed here automatically via GitHub Actions.
