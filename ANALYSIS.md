# Full analysis: "Phantom WP" Android spyware (silentnode.ghostlink)

Sample found on an Android 16 phone and analysed on 14 December 2026. Static analysis only: the malware was never run and its server was never contacted.

## Summary

Phantom WP is a remote-access banking spyware. Once it is given Accessibility access, the operator can see the screen, control the phone, collect passwords and PINs and read messages, including one-time passwords.

## Identity

- App label: Phantom WP (a second label: Notification Reader)
- Installed package: `com.covhso.cbygoc` (random, may differ on other phones)
- Real code package: `dev.silentnode.ghostlink` (24 classes)
- APK SHA-256: `843a5cfa16fc9b3b032f763d58fe03fd4cdfc3fb8151d4ef6da98237654935e6`
- Signer: CN=xiawanli, C=CN (self-signed, proves nothing about identity)

## How it arrives

- It was not installed from the Play Store. A separate dropper app, `com.xjm.hkyhxis`, installed it on 4 December 2026. The dropper was no longer on the phone when it was checked.
- The code also names a dropper package `com.mentorship.national.govt` (its role is not verified).
- How the dropper reached this phone is unknown. A manually installed APK is the likely route (inference).
- A wallpaper site is built into the code, so it probably poses as a wallpaper app (inference).

## How it hides

1. `classes.dex` is only a loader. The real code is in `assets/bQUBNFPlYz`.
2. To unpack that asset: for each byte compute `((x ^ 39) - 53) ^ 103`, then gzip decompress.
3. The manifest is padded with about 56 MB of junk attributes to break analysis tools, and class names are random.
4. No launcher icon was seen.

## What the code can do

These are capabilities found in the code. It is not proof that each one was used.

- Read screen layout and text; remote tap, swipe, back, home and recent apps through Accessibility
- Stream and record the screen; hidden remote desktop; black screen to hide activity
- Capture the typed password, PIN or pattern; unlock the phone remotely
- Read notifications and messages (including OTPs) and report calls
- Camera, microphone and file transfer modules
- Grant itself permissions, block its own removal, uninstall apps
- A mode flag named for Indian banking; PhonePe is handled specifically

## What was seen on the infected phone

- Accessibility access was active and the service was running; the app was excluded from battery limits
- SMS permission was granted and had been used
- About 3.6 MB was sent and 14.3 MB received (content unknown)
- Camera, microphone, location and contacts permissions were not granted

## Server indicators

| Type | Value |
|---|---|
| Reporting URL | `hxxps://asiatomorrow[.]kxtool[.]online:8443/api/ingest` (sends Android ID, brand, model, event name) |
| Domain | `kxtool[.]online`, registered 8 October 2026, behind a proxy service |
| Control IP | `192.229.87[.]155`, main port `9999` |
| Other ports in the code | `5000`, `5055`, `5058`, `5059`, `5150`, `8888` |

Note: at the time of analysis, Cloudflare's malware-filtering DNS (1.1.1.2) still resolved this domain.

## Origin

The operator is not identified. Weak clues only: the code contains Bangla operator messages, and an AI prompt for reading transactions from messages uses bKash and BDT as its example. This leans towards a developer or operator from Bangladesh, but such kits are sold and reused, so it is not proof.

## Advice

See [README](README.md). If you were infected, assume that anything typed on the phone and any OTP received while the app was installed may have been exposed.

## Reports

Abuse reports were sent on 14 December 2026 to the domain registrar, the proxy provider and the server host.
