# opencode-termux

Self-contained Termux (`aarch64`) builds of [`anomalyco/opencode`](https://github.com/anomalyco/opencode). No extra packages, `proot`, or root required. New upstream releases are checked hourly.

Latest build: [`v2.6.7`](https://github.com/rvnka/opencode-termux/releases/tag/v2.6.7), updated 2026-12-28 16:22 UTC.

## Install

Latest release:

```sh
curl -fsSL -o "${TMPDIR:-$PREFIX/tmp}/opencode.deb" https://github.com/rvnka/opencode-termux/releases/latest/download/opencode-latest-aarch64.deb && dpkg -i "${TMPDIR:-$PREFIX/tmp}/opencode.deb" && rm -f "${TMPDIR:-$PREFIX/tmp}/opencode.deb"
```

This version (`v2.6.7`):

```sh
curl -fsSL -o "${TMPDIR:-$PREFIX/tmp}/opencode.deb" https://github.com/rvnka/opencode-termux/releases/download/v2.6.7/opencode_2.6.7_aarch64.deb && dpkg -i "${TMPDIR:-$PREFIX/tmp}/opencode.deb" && rm -f "${TMPDIR:-$PREFIX/tmp}/opencode.deb"
```

Manual: download [`opencode_2.6.7_aarch64.deb`](https://github.com/rvnka/opencode-termux/releases/download/v2.6.7/opencode_2.6.7_aarch64.deb), then run:

```sh
dpkg -i opencode_2.6.7_aarch64.deb
```

## Uninstall

```sh
dpkg -r opencode
```

Optionally remove configuration and session data:

```sh
rm -rf ~/.config/opencode ~/.local/share/opencode
```

## How it works

- Repackages upstream `opencode-linux-arm64-musl.tar.gz` without altering Bun's embedded module graph.
- Uses a patched `musl` 1.2.6 loader for Termux DNS/hosts paths and self-reexec forwarding.
- Bundles Alpine v3.25 `libgcc` and `libstdc++`, CA certificates, and `ripgrep` 16.0.0 (fallback on `PATH`).
- Clears Termux's `LD_PRELOAD` and `LD_LIBRARY_PATH` in the launcher.
