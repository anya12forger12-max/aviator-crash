# GP Aviator APKs

Permanent public downloads for the Android builds.

- Debug APK: `gp-aviator-debug.apk`
- Signed release APK (v7 audit build): `gp-aviator-release.apk`
- Signed release APK (v0.1.1 main, versionCode 9): `gp-aviator-release-v0.1.1.apk`
- SHA-256 checksums: `SHA256SUMS.txt`
- Current gateway URL: `gateway-url.txt` in this branch

Direct URLs:

- https://raw.githubusercontent.com/anya12forger12-max/aviator-crash/apk-release/gp-aviator-debug.apk
- https://raw.githubusercontent.com/anya12forger12-max/aviator-crash/apk-release/gp-aviator-release.apk
- https://raw.githubusercontent.com/anya12forger12-max/aviator-crash/apk-release/gp-aviator-release-v0.1.1.apk

## Install link

The running platform also serves the current release APK with the Android
package MIME type, so the browser offers the install prompt instead of an
opaque download:

    <current gateway origin>/download/gp-aviator.apk

The gateway origin is the value in `gateway-url.txt` (a Quick Tunnel URL that
changes on restart, which is why the raw GitHub links above are the permanent
ones). The served file is the same signed build as
`gp-aviator-release-v0.1.1.apk`; verify it against `SHA256SUMS.txt`.

## Choosing a build

`gp-aviator-release.apk` (version code 7) is the older audit build from branch
`fix/audit-findings` at `de8846f`.

`gp-aviator-release-v0.1.1.apk` (version code 9) is the current-main build: v0.1.1
plus the merged operator age-attestation path and the gateway pointer refresh.
Both read `gateway-url.txt` at startup and can be pointed at a gateway from
Settings, so a tunnel restart does not strand installed apps. They are signed
with the same key, so version code 9 upgrades the older install.

The gateway is an ephemeral Cloudflare HTTP/2 Quick Tunnel and can change when
the tunnel or machine restarts. A published change to `gateway-url.txt` reaches
installed apps that read the pointer without a new APK. A URL saved in Settings
is an explicit override. The quick tunnel targets the hardened nginx port 8444,
which blocks admin routes.

Both signed APKs use `CN=Aviator, O=GP, C=US` (certificate SHA-256
`a8b758c357110b3e6b72634f41ccf7c204f6b13914494a5f0d36d8688cb01bc0`) and verify
with APK Signature Scheme v2 and v3. Devices with an older signing identity must
uninstall the old app first.
