# Kith releases

Signed Android builds of Kith, plus the `version.json` file the app reads for
in-app updates.

Kith is invite-only. Downloading the APK does not give you an account; you need
an invite from a member, and a test device authorised by the maintainer.

## Latest

- Version 0.1.0 (`versionCode` 1)
- APK: see the Releases page
- User guide: attached to the same release

Verify a download:

```bash
sha256sum kith-v0.1.0.apk
# 43436088346523c97193993aee45d543cf2b1e3742b70d578ab412899be802f5
```

`version.json` on `main` is the update manifest:

```json
{
  "versionCode": 1,
  "versionName": "0.1.0",
  "apkUrl": "https://github.com/dev-learner-supreme/kith-releases/releases/download/v0.1.0/kith-v0.1.0.apk",
  "sha256": "43436088346523c97193993aee45d543cf2b1e3742b70d578ab412899be802f5"
}
```

Kith compares `versionCode` with its own, downloads over HTTPS, verifies the
SHA-256 and the Android package signature, then opens the system installer.
Android still asks for permission to install unknown apps the first time.

Source: https://github.com/dev-learner-supreme/kith
