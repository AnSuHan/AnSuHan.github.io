---
title: "KeyFlux Privacy Policy"
permalink: /keyflux/privacy/
layout: single
author_profile: false
toc: true
product: keyflux
lang: en
alt_lang: /keyflux/privacy/ko/
alt_lang_label: "한국어"
effective_date: "2026-12-24"
updated: "2026-12-24"
---

{% include doc-meta.html %}

Developer: An Suhan (안수한) — glorygem195@gmail.com

## 1. Summary

KeyFlux does not collect, transmit, or sell any personal information. It makes no network connections, and
your rules and settings are stored only on your PC. There is no KeyFlux server, no analytics, and no
advertising.

## 2. How keystrokes are handled

To find and replace the triggers you register, KeyFlux **monitors keystrokes in real time** and types the
replacement text back as keystrokes. Keystrokes are processed in memory only while matching triggers. They
are not written to disk and are not sent anywhere.

Only if you turn on **Settings → Debug log** yourself are the detected keys and replacement steps written to
a log file on your PC (`keyflux_debug.log`) for troubleshooting. This option is off by default and the log
never leaves your PC. Please turn it off and delete the file when you are done troubleshooting.

## 3. What KeyFlux stores

- **Rules** — the triggers, replacement text and groups you create (`.keyflux_rules.json`)
- **Settings and variables** — matching options, language and reusable variables (`.keyflux_settings.json`,
  `.keyflux_variables.json`)
- **Start with Windows** — if you turn it on, KeyFlux registers itself in Windows Task Scheduler (or the
  startup list).

Files are stored in your user folder (`%USERPROFILE%`), or next to the executable if a `rules.json` is there.

## 4. What KeyFlux never does

- No data is sent to the developer or to any third party.
- No tracking, analytics, advertising, or profiling.
- It does not read your clipboard, screen, or files.
- Your data is never sold or shared.

## 5. Processors and international transfer

Because no data reaches the developer, there is no processor acting on our behalf and no transfer of your
data abroad by us.

## 6. Retention and deletion

- Rules and settings stay on your PC until you delete them or uninstall the app.
- Uninstalling the app and deleting the KeyFlux files in your user folder (section 3) removes all data.
- The developer keeps no copy.

## 7. Children

KeyFlux is a general-purpose tool and is not directed at children under 13.

## 8. Your rights

All data is on your PC, so you can view, change or delete it at any time.

## 9. Changes

When this policy changes, the effective date at the top of this page is updated. Earlier versions remain in
the public repository history.

## 10. Contact

An Suhan — [glorygem195@gmail.com](mailto:glorygem195@gmail.com)
