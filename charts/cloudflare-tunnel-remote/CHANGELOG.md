# Changelog for cloudflare-tunnel-remote

## 0.2.18

- Bump default cloudflared `appVersion` from `2026.11.2` to `2026.12.1` (multi-arch digest `sha256:f982e967f083fdb1c6da08954f21e839e117c269f914ec84bfb364f944788cc7`, `linux/amd64` + `linux/arm64`; `latest` points to the same digest). Catches the chart up to current stable, superseding the pending bot PR #510 which targeted `2026.12.0`.

## 0.2.12

- Make `livenessProbe` configurable via values (defaults preserve prior behaviour)
