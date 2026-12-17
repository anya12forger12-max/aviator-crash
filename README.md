# GP Aviator APK

One app, one download.

- Install page: https://anya12forger12-max.github.io/aviator-crash/
- Direct APK: https://raw.githubusercontent.com/anya12forger12-max/aviator-crash/apk-release/gp-aviator-release.apk
- SHA-256 checksums: `SHA256SUMS.txt`
- Current gateway URL: `gateway-url.txt` in this branch

`gp-aviator-release.apk` is the current signed release build (version code 9,
from main: v0.1.1 plus the operator age-attestation path and the gateway pointer
refresh). It reads `gateway-url.txt` at startup and can also be pointed at a
gateway from Settings, so a tunnel restart does not strand installed apps.

The gateway is an ephemeral Cloudflare HTTP/2 Quick Tunnel and can change when
the tunnel or machine restarts. A published change to `gateway-url.txt` reaches
installed apps without a new APK. A URL saved in Settings is an explicit
override. The quick tunnel targets the hardened nginx port 8444, which blocks
admin routes.

The APK is signed with `CN=Aviator, O=GP, C=US` (certificate SHA-256
`a8b758c357110b3e6b72634f41ccf7c204f6b13914494a5f0d36d8688cb01bc0`) and verifies
with APK Signature Scheme v2 and v3. Devices with an older signing identity must
uninstall the old app first.
