# cs-platform-packages

Debian packages that cs-platform's servers install and Debian doesn't provide. To be renamed from
`vaultwarden-builds` and made public, so servers download without a token.

Each release holds one build: amd64 and arm64 packages, their checksums, and the pinned inputs.
cs-platform pins them in `versions.yml`. It is not an apt repository.

## Vaultwarden

Made by cs-platform's `just vaultwarden-build`: by default from the official image's binary and
web vault, or compiled with cargo. Vaultwarden is AGPL-3.0:
https://github.com/dani-garcia/vaultwarden
