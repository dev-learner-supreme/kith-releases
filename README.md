# Kith releases

Signed Android builds of Kith, plus the `version.json` file the app reads for
in-app updates.

Kith is invite-only. Downloading the APK does not give you an account; you need
an invite from a member, and a test device authorised by the maintainer.

## Latest

- Version 0.1.2 (`versionCode` 3)
- APK: see the Releases page
- User guide: attached to the same release

Verify a download:

```bash
sha256sum kith-v0.1.2.apk
# 53b3dd71b0a16740f0d1074edd1bc9d14e22503d7ba009720422e109d2c8c533
```

`version.json` on `main` is the update manifest:

```json
{
  "versionCode": 3,
  "versionName": "0.1.2",
  "apkUrl": "https://github.com/dev-learner-supreme/kith-releases/releases/download/v0.1.2/kith-v0.1.2.apk",
  "sha256": "53b3dd71b0a16740f0d1074edd1bc9d14e22503d7ba009720422e109d2c8c533"
}
```

Kith compares `versionCode` with its own, downloads over HTTPS, verifies the
SHA-256 and the Android package signature, then opens the system installer.
Android still asks for permission to install unknown apps the first time.

Source: https://github.com/dev-learner-supreme/kith
