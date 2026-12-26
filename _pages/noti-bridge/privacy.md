---
title: "noti-bridge Privacy Policy"
permalink: /noti-bridge/privacy/
layout: doc
author_profile: false
toc: true
product: noti-bridge
lang: en
alt_lang: /noti-bridge/privacy/ko/
alt_lang_label: "한국어"
effective_date: "2026-12-26"
updated: "2026-12-26"
---

{% include doc-meta.html %}

Developer: An Suhan (안수한) — glorygem195@gmail.com · Applies to the noti-bridge Android, Windows, macOS and iOS apps

## 1. Summary

- The developer runs no server that relays notifications and never receives or stores your notification content.
- Notification content goes only to devices you paired yourself, end-to-end encrypted.
- Notification content stored on a device is encrypted and deleted after 24 hours.
- No ads, analytics or crash reporting, and no usage statistics for the developer.
- Only if you sign in to the optional account are your email, device list and filters stored in Google Firebase.
  Notification titles and text are never uploaded.
- Only if you agree and turn on statistics in the app's **Stats** tab, the app name and ID, arrival time, removal time
  and type, and receiving device of each notification are saved to your account and shown to you as statistics.
  Without that consent the Stats screen stays closed and nothing is collected.

## 2. Information the app handles

| Information | Why | Where it is |
|---|---|---|
| Notification content: app name and ID, title, body, button titles, app icon | Show the same notification on your paired devices and keep dismissals, buttons and replies in sync | The device it came from, your paired devices |
| Replies | Deliver a reply typed on another device to the original app | The sending device, the device with the original notification |
| Device info: device name, OS, app version | Show your paired devices | Your paired devices, and your account if you sign in |
| Device keys: a public and private key per device | Identify devices and encrypt connections | The private key never leaves its device |
| Connection info: IP address, relay address | Connect your devices | Your paired devices, the connection services in section 4 |
| Per-app rules, filters (app names and IDs, keywords), Do Not Disturb, language | Work the way you set it up | That device and your paired devices; filters also in your account if you sign in |
| Camera image | Scan the pairing QR code | Processed on the device only, never saved or sent |
| Account (optional): email, sign-in method, linked Google account ID and display name, sign-in token | Share the device list and filters between devices on the same account | Google Firebase; the token is stored encrypted on the device |
| Notification statistics (optional, with your consent): name and ID of the app that posted it, arrival time, removal time and type (removed or timed out), whether it was a now-playing notification, whether its text was hidden, receiving device, the statistics setting | Show you statistics of your notifications by app, day and hour | Google Firebase (your account); kept encrypted on the device until uploaded |

The app reads other apps' notifications using the operating system's **notification access**, which works only
after you allow it. The Android app looks up the app that posted each notification to show its name and icon; it
never builds or sends a list of installed apps. The Microsoft Store version of the Windows app also sends your
PC's notifications to your paired devices if you allow it. Banking and authenticator apps have their text hidden
by default, and you can allow, hide text or block each app.

## 3. What the app never does

- It never sends notification titles, text or buttons, replies or app icons to the developer or uploads them to your account.
- No advertising, tracking or profiling. Notification statistics are visible only to you; the developer does not view or analyze them.
- Your data is never sold or shared with anyone other than the services in section 4.

## 4. Processors and international transfer

| Recipient | What | When | Location |
|---|---|---|---|
| Google LLC — Firebase Authentication | Email, sign-in method, linked Google account ID and display name | Only when you sign in | Google data centers, including the United States |
| Google LLC — Cloud Firestore | Device list, filters, statistics setting, and notification statistics if you agreed | While you are signed in and syncing | South Korea (Seoul region) |
| n0 (developer of iroh) — public relay and address lookup | Device public key, IP address, connection addresses. Notification content is end-to-end encrypted and n0 cannot read it | While the app keeps its connection | Servers run by n0 outside Korea |

Nothing is sent to Firebase unless you sign in. On your local network the app finds devices with mDNS, so other
devices on that network can see a device's public key.

## 5. Retention and deletion

- Notifications and sync records are stored encrypted in a database on the device, and notification content is
  deleted after 24 hours. Encryption keys are protected by DPAPI on Windows, the Keychain on macOS and iOS, and the
  Android Keystore on Android.
- Unpairing deletes the records for that device. Uninstalling the app deletes all data stored on the device.
- Account data is kept until you delete the account. Signing out removes that device from your account's list.
- Per-notification statistics records are deleted after 90 days. Daily per-app counts are kept until you delete the
  statistics or your account. Turning statistics off stops collection and deletes records not yet uploaded.

## 6. Deleting your account and data

Open **Settings → Account → Delete account** in the app to delete your account and the device list, filters and
notification statistics stored in Firebase right away. To delete only the statistics, use **Stats → Delete saved statistics**. If you cannot use the app, follow [Account & Data Deletion](/noti-bridge/account-deletion/).

## 7. Children

noti-bridge is not directed at children and does not collect age information.

## 8. Your rights

You can view and delete your account data in the app, and request access, correction, deletion or a stop to
processing at the contact below. Data on a device can be deleted in the app or by uninstalling it.

## 9. Changes

When this policy changes, the effective date at the top is updated, and earlier versions stay in the public
repository history.

## 10. Contact

An Suhan — [glorygem195@gmail.com](mailto:glorygem195@gmail.com)
