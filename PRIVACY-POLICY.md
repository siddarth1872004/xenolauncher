# Privacy Policy for Xeno — Minimal Launcher

**Last updated:** December 24, 2026

## Overview

Xeno ("the app") is a free, closed-source Android launcher, with an optional one-time purchase (Xeno Pro) sold through Google Play, built on the principle of minimal data collection. This privacy policy describes what data the app collects, how it uses that data, and your rights regarding your privacy.

**TL;DR:** Xeno does not collect, transmit, or store any personal data on remote servers. All configuration, widget settings, home screen layouts, and preferences are stored locally on your device only.

---

## 1. What Data Does Xeno Collect?

### Local Data (Stored Only on Your Device)

Xeno stores the following data **entirely on your device** in its private application directory (`/data/data/com.xeno.launcher/`):

- **Home screen layout & configuration** — positions, sizes, rotations, and alignment of items and widgets you place
- **Widget settings** — configurations for Clock, Calendar, Habit counters, Timers, Notes, and other built-in widgets
- **User preferences** — theme choices, gesture settings, freeform editing toggles, icon pack selections, and visual customizations
- **App drawer state** — sorted app list, app labels, and folder assignments, plus your last five drawer searches (turning Search history off also forgets them)
- **App lock & app timer settings** — which apps are locked and each timer's daily allowance
- **Pictures and files you add** — photos you pick for albums, icons or stickers, fonts and icon packs you import from a file, and a copy of your wallpaper for the Blur filter; Xeno keeps its own copy of each so they keep working
- **Preset/backup exports** — snapshots of your entire launcher state, made when you ask for them, or on a schedule if you turn on automatic backups, and saved where you choose
- **Notification digest** — if you use it, which notifications were held back, from which app and when they are due back, never what they say

### Data NOT Collected

Xeno **does not**:
- Collect or transmit your personal information (name, email, phone number, location, etc.)
- Send analytics, crash reports, or telemetry to any remote server
- Keep its own record of your app usage, home screen activity, or widget interactions (with Usage access granted, it reads Android's on-device usage totals for the features listed under `PACKAGE_USAGE_STATS` below, and keeps no log of its own)
- Require cloud sign-in or account creation
- Integrate with third-party advertising or tracking services
- Collect browsing history, contacts, calendar events, or other private data (when a widget or search shows such data, Xeno reads it on demand from Android's own on-device providers to display it, and never keeps or sends it)

---

## 2. Permissions Explained

Xeno requests the following Android permissions — this list is kept in
sync with the app's actual manifest, not a generic template:

| Permission | Why Needed |
|---|---|
| `QUERY_ALL_PACKAGES` | Xeno is a home screen replacement. Listing and launching your installed apps — the app drawer and home screen — cannot work without it. The list is never transmitted off your device. |
| `SET_WALLPAPER` | Only used if you set a wallpaper from Xeno (Settings › Appearance › Wallpaper: a photo you pick, a flat colour, or a gradient made from your accent colour). |
| `ACCESS_WIFI_STATE` | Used only to show connectivity status where relevant (e.g., a Quick Settings-style toggle). No network requests are made using this. |
| `EXPAND_STATUS_BAR` | Lets a tap on the status bar area open the notification shade, matching standard Android home-screen behaviour. |
| `REQUEST_DELETE_PACKAGES` | Lets you uninstall an app directly from the app drawer's long-press menu, using Android's own uninstall confirmation dialog. |
| `SET_ALARM` (`com.android.alarm.permission.SET_ALARM`) | Used only when you tap Xeno's Clock widget and haven't picked a clock app for it: Xeno asks your device's own clock app to show its alarms (some clock apps only accept that request from apps holding this permission). Xeno never sets, changes or reads alarms itself. |
| `KILL_BACKGROUND_PROCESSES` | Used only when you pick **Force stop** from an app's long-press menu on the home screen: Xeno stops that one app's background processes, then opens its App info page so you can use Android's own Force stop button. |
| `PACKAGE_USAGE_STATS` | **Optional.** Read on demand from Android's on-device usage stats for: your daily screen-time total, app timers (how long an app has been used today, against its allowance), the app drawer's "Most used" sort, Recent row and Suggested now row, the screen time charts, and the "Your year in Xeno" summary, which leaves your phone only if you share its picture. Never transmitted by Xeno. These features are simply hidden or fall back to A–Z if you don't grant it. |
| `READ_CALENDAR` | **Optional.** Used by the calendar widgets to show upcoming events, by the app drawer's search to find events (off until you turn it on), and by presets you set to switch while an event is on. Read directly from your device's calendar provider when needed. Never stored or transmitted; these features show or do nothing if you don't grant it. |
| `READ_EXTERNAL_STORAGE` (Android 12 and below only) | **Optional.** Lets the wallpaper features read your current wallpaper to blur, tint or preview it. Photos you pick for albums, icons or stickers go through Android's photo picker and need no permission. |
| `ACCESS_HIDDEN_PROFILES` (Android 15+) | Lets the app drawer show your private space apps in their own section, while it is unlocked. |
| `USE_BIOMETRIC` | **Optional.** Used only by App lock, to ask for your fingerprint, face or screen lock (Android's own prompt) before a locked app opens. Xeno never sees or stores biometric data. |

Three more permissions are requested as special access grants, not plain
manifest permissions, and only if you choose to use the features they power:

| Feature | What it needs |
|---|---|
| Double-tap-to-lock | Requests **Device Administrator** access, scoped to the lock-screen policy alone. Xeno performs no other device management and cannot wipe, encrypt, or otherwise manage your device. |
| Notification badges, previews, digest & media widget | Requests **Notification access**. Notification contents are read to show a badge dot, media-player controls, the playing song's title and artwork, the optional Notifications widget, or an app's latest notification when you hold its icon; they are kept in memory only while shown, never stored or transmitted. The optional Notification digest asks Android to hold back notifications from apps you pick and return them later; Xeno saves only which notification, which app and when. |
| Gesture system actions (Accessibility lock method) | **Optional**, off by default. Requests the **Accessibility service**, only after an in-app explanation you must accept, so a gesture you assign can lock the screen (keeping fingerprint unlock working), open recent apps, go back, show the power menu or take a screenshot. The service reads no screen content and receives no accessibility events; nothing is stored or transmitted. |

`QUERY_ALL_PACKAGES` and the plain install-time permissions above are
granted when you install Xeno. Everything marked optional, and the special
access grants, are asked for only when you turn on the feature that uses
them. If you deny one, Xeno simply skips that feature rather than failing.

---

## 3. Data Storage & Security

### Where Your Data Lives

- **On-device storage:** All configuration and user preferences are stored in Xeno's private application directory (`/data/data/com.xeno.launcher/`). Only Xeno can read and write to this directory.
- **Shared system data:** Calendar events are stored by Android's own system providers. Xeno reads from these only when you explicitly use a widget or feature that requires it.
- **Optional exports:** If you make a backup or preset export, it is saved in the location you choose (e.g., Documents folder, Downloads, or an external SD card). Automatic backups are off until you turn them on and pick a folder; Xeno then saves your setup there by itself. If that folder is synced by a cloud app, that app may upload the files.
- **Moving to a new phone:** If you use Android's own phone-to-phone transfer, your Xeno setup is copied to the new phone with your other apps.

### Encryption & Security

- Xeno stores its local data in the app's sandboxed directory with Android's built-in file permissions. No additional encryption is applied at the application level; Android's system-level encryption (if enabled on your device) protects all app data by default.
- Xeno does not transmit data over the internet, so there is no risk of interception during transmission.
- Sensitive configuration (like app shortcuts and widget settings) is never logged, and is not exposed to other apps unless you turn on automation (see section 5).

---

## 4. Third-Party Services

Xeno does **not** use any third-party analytics, crash-reporting, or tracking services. The app is entirely self-contained and communicates with Android system services only to:

- Query installed apps (via `PackageManager`)
- Read calendar data (via `CalendarProvider`, if you use a calendar feature)
- Read the other on-device data listed in section 2, only for the features you turn on there (usage totals, notifications)
- Access system settings and themes

Two things go through Google Play itself, under Google's own privacy policy: buying or restoring Xeno Pro, and downloading your language if it wasn't part of the install. Xeno has no internet permission and sends nothing itself.

---

## 5. Sharing Data

### With Other Apps

- Xeno does not automatically share your data with other apps.
- If you explicitly create a backup/preset export and share it (e.g., via email or cloud storage), you are choosing to share that data. The file itself is not protected and can be read by any app you grant it to.
- **Automation** (for apps such as Tasker) is off by default. While you have it on, other apps on your phone can switch your presets and read or change Xeno's variables, including the name of the current preset and page.
- **XenoForge and AI chatbots:** Xeno has no AI of its own. If you ask for a design this way, Xeno writes a request with your choices and what you typed, and you copy or share it to a chatbot you choose, with a picture if you attach one. To change a design, the request also holds that design. For up to three hours after you copy a request, Xeno checks the clipboard when it is open, so it can pick up the chatbot's answer; it uses the text only if it is a Xeno design. The chatbot's own privacy policy covers what you send it.
- **Search shortcuts** (such as Google, YouTube, Maps, Wikipedia or Google Play) open that service in your browser or its app with the words you typed, only when you open that result.
- Links in Xeno (such as Google Play, X, Discord, email, and font or sticker sites) only open in the app you choose, such as your browser. Xeno sends nothing itself. What happens there is covered by that service's own privacy policy.
- If a calendar widget is displayed, that data comes from your device's system providers, not from Xeno. Xeno only reads and displays it; it does not transmit it elsewhere.

### With Developers

- No personal data is sent to Xeno's developers or maintainers.
- If you report a bug or send feedback by email, **only the information you voluntarily include** is shared; Xeno does not collect crash data automatically.

---

## 6. Data Retention

- **As long as you use Xeno:** All on-device configuration persists until you uninstall the app.
- **After uninstalling:** Your data is automatically deleted when you remove Xeno (standard Android behavior). The app has no residual data lingering on your device.
- **Backups you create:** Any backup or preset exports, automatic ones included, remain until you delete them. You are responsible for managing these files.

---

## 7. Your Rights & Choices

### Access & Export

You can export your entire home screen configuration, widget settings, and preferences as a backup file at any time (via **Settings → Presets → Export**). This file can be imported on another device or kept as a record.

### Delete Your Data

All data associated with Xeno is deleted when you uninstall the app. There is no cloud account and no login. If Android's own backup is on, it keeps one small file in your Google account that records whether you bought Xeno before it became free; you can delete it with your other app backups in your Google account settings.

### Opt-Out

- You can deny permissions at any time via your device's **Settings → Apps → Xeno → Permissions**. Features relying on a denied permission will simply be unavailable.
- You can remove any widget, or delete a folder or item, directly from the home screen at any time.
- You can pick your language at first setup or any time after, via **Settings → Appearance → Language**.

---

## 8. Changes to This Policy

We may update this privacy policy to reflect changes in the app or legal requirements. The "Last updated" date at the top of this document will always show the most recent revision. Significant changes will be announced in release notes.

Your continued use of Xeno after an update to this policy constitutes acceptance of the new terms.

---

## 9. Contact & Support

If you have questions about this privacy policy, wish to report a privacy concern, or want to clarify what data Xeno collects, please contact us:

- **Email:** xenobuildssupport@gmail.com

Xeno's source is closed (see "closed-source" above), so there is no
public issue tracker for the app itself — email is the direct channel.
The GitHub repository hosting this policy page contains only this page's
own files, not the app's source.

---

## 10. Compliance & Legal

This app is provided "as is" without any warranties. Xeno complies with:

- **Android Data Security & Privacy Requirements** — as mandated by Google Play
- **GDPR** (where applicable) — Xeno's minimal data collection and no cross-border transmission means GDPR implications are minimal
- **CCPA** (California Consumer Privacy Act) — Users in California have the right to know what data is collected and request deletion; Xeno's model (local-only storage) means you always own and control your data

No personal data is collected, stored remotely, or sold to third parties.

---

**Xeno is built on the principle that your phone, your data, your launcher.** We respect that principle in every design decision.
