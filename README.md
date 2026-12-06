# Kith releases

Signed Android builds of Kith, plus the `version.json` file the app reads for
in-app updates.

Kith is invite-only. Downloading the APK does not give you an account; you need
an invite from a member, and a test device authorised by the maintainer.

## Latest

- Version 0.1.1 (`versionCode` 2)
- APK: see the Releases page
- User guide: attached to the same release

Verify a download:

```bash
sha256sum kith-v0.1.1.apk
# 7a4e5102adad17b9978a4641d2942f6111429f8c256807a438c23fc5d412c0e6
```

`version.json` on `main` is the update manifest:

```json
{
  "versionCode": 2,
  "versionName": "0.1.1",
  "apkUrl": "https://github.com/dev-learner-supreme/kith-releases/releases/download/v0.1.1/kith-v0.1.1.apk",
  "sha256": "7a4e5102adad17b9978a4641d2942f6111429f8c256807a438c23fc5d412c0e6"
}
```

Kith compares `versionCode` with its own, downloads over HTTPS, verifies the
SHA-256 and the Android package signature, then opens the system installer.
Android still asks for permission to install unknown apps the first time.

Source: https://github.com/dev-learner-supreme/kith
