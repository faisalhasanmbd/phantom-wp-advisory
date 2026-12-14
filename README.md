# Warning: "Phantom WP" Android spyware targeting banking users in India

**This app can control your phone remotely, watch your screen, capture your PIN and passwords, and read your OTPs.**

Found on an Android 16 phone in December 2026. Findings are from static analysis; the malware was not run and its server was not contacted.

## Is it on your phone?

1. Open Settings and search for **Accessibility**. An unknown app switched on there (for example "Phantom WP" or "Notification Reader") is a danger sign.
2. In Settings > Apps, look for an app that has no icon on your home screen.
3. If a banking app says payments are blocked or warns about screen access, do not ignore it.

## If you find it

1. Cut the internet at once (Airplane mode).
2. From **another**, clean phone, have your bank/UPI checked or blocked and change your passwords.
3. Uninstall the app, then factory reset (do not restore an old app backup).
4. In India, call **1930** and file a complaint at cybercrime.gov.in.

## How to stay safe

- **Never install an APK** received on WhatsApp, SMS or from a website.
- **Never give Accessibility** to an app that is not an accessibility tool.
- Keep Play Protect on. On Android 16, turn on Advanced Protection.

## What it can do (from the code)

Remote control through Accessibility, screen streaming and recording, hidden remote desktop, black screen overlay, PIN/password/pattern capture, notification and OTP reading, camera/microphone/file modules, resisting its own removal, and a mode aimed at Indian banking apps.

**[Read the full analysis](ANALYSIS.md)**

## Indicators

| Type | Value |
|---|---|
| Label | Phantom WP, Notification Reader |
| Code package | `dev.silentnode.ghostlink` |
| Installed package (random, may differ) | `com.covhso.cbygoc` |
| Dropper packages | `com.xjm.hkyhxis`, `com.mentorship.national.govt` (second one seen in code only) |
| APK SHA-256 | `843a5cfa16fc9b3b032f763d58fe03fd4cdfc3fb8151d4ef6da98237654935e6` |
| Server | `asiatomorrow[.]kxtool[.]online:8443` path `/api/ingest` |
| Control IP | `192.229.87[.]155` port `9999` (also 5000, 5055, 5058, 5059, 5150, 8888) |

## Technical note

`classes.dex` is only a loader. The real code is in `assets/`, unpacked per byte as `((x ^ 39) - 53) ^ 103`, then gzip. The manifest is padded with junk attributes to break analysis tools.

No malware sample is published here. Abuse reports were sent to the domain registrar, the proxy provider and the server host on 14 December 2026.
