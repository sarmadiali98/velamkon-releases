# Release status

## 0.1.1 — signed candidate, not publicly released

Status as of 15 December 2026:

- Debug and release builds and automated verification passed on the development CI.
- The owner generated a permanent release certificate and signed the candidate locally.
- The developer's VirusTotal report displayed 0/66 security vendor detections. This does not prove security or imply Google approval.
- Google Play Protect blocked installation of the signed APK on the developer's test device.
- A Play Protect appeal was submitted. No decision or confirmed review timeframe is available.
- Physical-device acceptance, publication of the signed APK, and final permission/security review remain outstanding.

The candidate includes independent full/companion/disabled modes for calls and SMS, scheduled rules, exceptions, blocked-call history, experimental SMS quarantine/recovery, Persian and English UI, and updated appearance assets.

The public release will include the actual signed APK, version, SHA-256 file checksum, signing certificate fingerprint and known limitations after acceptance. No APK or private signing material is stored in this repository at this stage.

Do not interpret the CI or antivirus results as a production-readiness guarantee. Do not bypass Android security protections. Follow [Installation](INSTALL.md) and [Privacy](PRIVACY.md).
