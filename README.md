# ZeroClaw WhatsApp Binary

Custom [ZeroClaw](https://github.com/zeroclaw-labs/zeroclaw) build with `--features whatsapp-web` enabled.

This repo exists because the official ZeroClaw prebuilt binaries don't include WhatsApp Web support. The [ZeroClaw Deployer](https://github.com/nunopoco/ZeroClaw-OCI-Deployer) downloads the binary from this repo's releases during VM provisioning.

## How it works

1. A GitHub Actions workflow clones the official ZeroClaw repo at a specified version tag
2. Builds with `cargo build --release --features whatsapp-web --locked`
3. Packages the binary as `zeroclaw-x86_64-linux-whatsapp.tar.gz`
4. Publishes it as a GitHub Release asset (publicly downloadable)

## Download

```bash
curl -fsSL https://github.com/nunopoco/zeroclaw-whatsapp-bin/releases/latest/download/zeroclaw-x86_64-linux-whatsapp.tar.gz | tar xz
install -m 0755 zeroclaw ~/.cargo/bin/zeroclaw
