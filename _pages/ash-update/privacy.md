---
title: "ash-update Privacy Policy"
permalink: /ash-update/privacy/
layout: doc
author_profile: false
toc: true
product: ash-update
lang: en
alt_lang: /ash-update/privacy/ko/
alt_lang_label: "한국어"
effective_date: "2026-12-02"
updated: "2026-12-02"
---

{% include doc-meta.html %}

Developer: An Suhan (안수한) — glorygem195@gmail.com

## 1. What ash-update is

ash-update is a command-line tool that a developer runs on their own computer to publish their own apps to
app stores and to manage their own AdMob settings. There is no ash-update server. The tool talks directly
from the developer's computer to Google's APIs.

## 2. Google user data it accesses

Only when the developer signs in for the AdMob feature, ash-update requests these Google OAuth scopes:

| Scope | What it is used for |
|---|---|
| `https://www.googleapis.com/auth/admob.readonly` | List the developer's AdMob apps and ad units, to check that the IDs in their app project match |
| `https://www.googleapis.com/auth/admob.monetization` | Create AdMob apps and ad units in the developer's own account when asked to |

The data read is limited to AdMob app and ad unit names, IDs, platforms and formats. ash-update does not read
earnings reports, payment information, or any other Google account data.

## 3. How the data is used, stored and shared

- The data is used only to perform the command the developer ran, and to write ad unit IDs into the
  developer's own project files.
- The OAuth refresh token is stored only on the developer's computer (`~/.ash-update/admob.json`). It is never
  sent anywhere except Google's OAuth endpoint.
- Nothing is sent to the developer of ash-update or to any third party. There is no analytics, no advertising
  and no tracking.
- ash-update's use and transfer of information received from Google APIs adheres to the
  [Google API Services User Data Policy](https://developers.google.com/terms/api-services-user-data-policy),
  including the Limited Use requirements.

## 4. Retention and deletion

The token stays on the computer until the developer deletes `~/.ash-update/admob.json`. Access can also be
revoked at any time at [myaccount.google.com/permissions](https://myaccount.google.com/permissions).

## 5. Changes

If this policy changes, the effective date at the top is updated and the change is described here.

## 6. Contact

An Suhan — [glorygem195@gmail.com](mailto:glorygem195@gmail.com)
