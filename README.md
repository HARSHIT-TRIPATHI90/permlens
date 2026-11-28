# PermLens

**An Android permission reference for security analysts, pentesters and curious users.**

Pick the permissions an app asks for, tell PermLens what kind of app it is, and see in seconds which requests are dangerous and which ones simply don't belong.

Inspired by [MalAPI.io](https://malapi.io) by mr.d0x, which does this for Windows APIs. PermLens does it for Android permissions.

**Live demo:** `https://YOUR-SITE.onrender.com` <!-- replace with your Render URL -->

<!-- Add a screenshot: ![PermLens screenshot](screenshot.png) -->

---

## Why use it

A flashlight app asking for `READ_SMS` is a red flag. A messaging app asking for the same thing is normal. A permission's risk depends on **what the app claims to be**, and most references ignore that. PermLens does not.

## Features

- **About 60 security-relevant permissions** across 9 categories: Network, SMS & Calls, Contacts & Calendar, Location, Camera & Mic, Storage & Media, Sensors, Overlay & Control, Install & System.
- **Severity for each permission:** Low, Medium, High or Critical.
- **Select one or many.** For each selected permission you get:
  - what it does
  - how attackers and malware abuse it
  - a **pentester view**: what to check when reviewing an app
  - the legitimate use
- **App-type check.** Choose from 14 app types (social media, calculator, flashlight, banking, game, keyboard and more). Every permission is marked **Expected**, **Unusual** or **Suspicious** for that type, and the risk score adjusts.
- **Overall verdict.** A risk level and score for the whole set, a severity breakdown, and the top 5 most dangerous permissions.
- **Risky combinations.** Detects known bad pairings, for example:
  - SMS read + internet (OTP theft)
  - Accessibility + overlay (banking trojan pattern)
  - Accessibility + device admin (hard to uninstall)
  - Install packages + internet (dropper)
- **Paste a manifest.** Paste `<uses-permission>` lines or `android.permission.X` names and PermLens selects them for you.
- **Search and filter** by name, category or severity.
- Light and dark themes, works on phones.

## Quick start

It is a single static file with no build step and no dependencies.

1. Download `index.html`.
2. Open it in any modern browser.

To host it, any static host works: Render, GitHub Pages, Netlify, Cloudflare Pages.

## How scoring works

Each permission has a base weight by severity (Low 1, Medium 3, High 6, Critical 10). The weight is then multiplied by how well the permission fits the chosen app type (about 0.6x if expected, 1.3x if unusual, 1.8x if suspicious). Detected risky combinations add a bonus. The total maps to an overall level.

Severity and scores are a judgement based on Android's own protection levels and how real malware and stalkerware use each permission. They are **not an official standard** and a high score does not prove an app is malicious.

## Customising the data

All permission data lives in the `p(...)` calls near the top of the script in `index.html`. Each entry has:

```
name, category, severity (1-4), what it does, abuse, pentester note, legitimate use,
expected-app-types, unusual-app-types, suspicious-app-types
```

Risky combinations are in the `COMBOS` list. Add or edit entries to fit your own needs.

## Contributing

Ideas and pull requests are welcome:

- more permissions (OEM-specific and newer Android versions)
- better pentester notes
- more app types
- corrections to severity ratings, with a short reason

## Responsible use

PermLens is for learning, app review and defence. Use it on apps and devices you own or are authorised to test.

## Credits

Concept inspired by MalAPI.io by mr.d0x.

## License

Add a license file (MIT is a common choice) before publishing.
