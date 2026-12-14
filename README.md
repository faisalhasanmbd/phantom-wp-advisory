# Warning: "Phantom WP" Android spyware targeting banking users in India

**Savdhaan:** yeh app aapka phone door se chala sakti hai, screen dekh sakti hai, PIN/password pakad sakti hai aur OTP padh sakti hai.

Found on an Android 16 phone in December 2026. Findings are from static analysis; the malware was not run and its server was not contacted.

## Kya aapke phone mein hai? (Check)

1. Settings mein **Accessibility** search karein. Koi anjaan app ON ho (jaise "Phantom WP" ya "Notification Reader"), to yeh khatre ka nishaan hai.
2. Settings > Apps mein aisi app dekhein jiska icon home screen par nahi hai.
3. Banking app "payments blocked" ya screen access ki warning de, to use andekha na karein.

## Mil jaye to

1. Turant internet band karein (Airplane mode).
2. Kisi **doosre** saaf phone se bank/UPI block ya check karwayein aur password badlein.
3. App uninstall karein, phir factory reset karein (purana app backup restore na karein).
4. **1930** par call karein aur cybercrime.gov.in par complaint karein.

## Bachav

- WhatsApp, SMS ya website se aayi **APK kabhi install na karein**.
- Jo app accessibility ke liye nahi bani, use Accessibility **kabhi na dein**.
- Play Protect ON rakhein; Android 16 par ho to Advanced Protection ON karein.

## What it can do (from the code)

Remote control through Accessibility, screen streaming and recording, hidden remote desktop, black screen overlay, PIN/password/pattern capture, notification and OTP reading, camera/microphone/file modules, resisting its own removal, and a mode aimed at Indian banking apps.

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
