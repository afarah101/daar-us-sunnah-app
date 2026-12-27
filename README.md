# Daar us Sunnah app

The app of Masjid Daar us Sunnah in Acton, London. Live on the [App Store](https://apps.apple.com/app/id6770364527) and [Google Play](https://play.google.com/store/apps/details?id=com.dusunnah.app). Users do not need an account.

## Features

| Feature | How it works |
|---|---|
| Prayer times | The masjid's own timetable comes from Firestore. For other cities, the app uses the AlAdhan API. |
| Notifications | Scheduled Cloud Functions send prayer, adhkār, lesson and event alerts through Expo push. A marker for each prayer alert prevents duplicates. |
| Qurʾān | Arabic with the Hilali and Khan English translation, full-text search, bookmarks, and audio timed to each verse for all 114 surahs. |
| YouTube | Three channels in the app through the YouTube Data API. A job checks for new videos every 15 minutes and notifies users. |
| Articles | A live feed from the masjid's website through the WordPress REST API. It has an in-app reader, an offline list and alerts for new articles. |
| Live audio | The masjid's Mixlr stream plays in the app and in the background, with lock screen controls. Users get an alert when it goes live. |
| Widgets | SwiftUI widgets for the iOS home and lock screens, and native Android widgets. |
| Adhkār, events and donations | Daily supplications, lessons and events, and links to donate. |

## Backend and operations

- **Firebase:** Firestore, Storage and Cloud Functions. Security rules give managers and admins different access.
- **Admin panel:** the masjid team manages prayer times, lessons, events and announcements without a developer.
- **AI timetable import:** code reads a typed PDF. A vision model reads a scan or a photo. Code then converts the times and checks them against the position of the sun.
- **Monitoring:** a scheduled health check looks for missed alerts and broken feeds, and sends an email alert.
- **Testing:** automated tests run on every pull request.

**Built with:** React Native, Expo, Firebase, Swift, TypeScript, Groq, PostHog, GitHub Actions, Vercel

This page is an overview. The code is private.
