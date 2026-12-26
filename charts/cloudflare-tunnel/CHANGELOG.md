# Changelog for cloudflare-tunnel

## 0.4.3

- Bump default cloudflared `appVersion` from `2026.12.1` to `2026.12.2` (multi-arch digest `sha256:1984c699f48667554b8249e4f4953bf3d217ec20a9f6974a3770fb79712087e4`, `linux/amd64` + `linux/arm64`; Docker Hub `latest` points to the same digest). Catches the standalone tunnel chart up to current stable, matching `cloudflare-tunnel-remote` `0.2.19`.

## 0.4.2

- Bump default cloudflared `appVersion` from `2026.12.0` to `2026.12.1` (multi-arch digest `sha256:f982e967f083fdb1c6da08954f21e839e117c269f914ec84bfb364f944788cc7`, `linux/amd64` + `linux/arm64`; `latest` points to the same digest)

## 0.4.1

- Bump default cloudflared `appVersion` from `2026.11.2` to `2026.12.0` (multi-arch digest `sha256:cfe98613e211b393c5dd7dfd7adc4d302a16d87d7601b5f193edf343cc1e0254`, `linux/amd64` + `linux/arm64`; `latest` points to the same digest)

## 0.4.0

- Bump default cloudflared `appVersion` from `2023.5.1` to `2026.11.2` (multi-arch digest `sha256:55c7e3e8d89d5e8d20b75a82f3602cbf98e06db406e73e282073cfdc5a9a3af6`)

## 0.3.1

- Make `livenessProbe` configurable via values (defaults preserve prior behaviour)
