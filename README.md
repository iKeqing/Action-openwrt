# Action-openwrt

Build custom OpenWrt firmware in the cloud with GitHub Actions.

This is a fork of [P3TERX/Actions-OpenWrt](https://github.com/P3TERX/Actions-OpenWrt) — a template that compiles OpenWrt from [Lean's LEDE source](https://github.com/coolsnowwolf/lede) inside a GitHub-hosted Ubuntu runner and uploads the resulting firmware as a build artifact (or, optionally, a Release). It removes the need for a local Linux toolchain to build a router image.

> Status: this fork is unmodified from upstream. The DIY scripts contain only commented-out examples and no `.config` is committed, so as-is the workflow will build a default LEDE image. Customize the files below before relying on it.

## How it works

Two workflows drive everything:

- **`Build OpenWrt`** (`.github/workflows/build-openwrt.yml`) — clones the source, applies your feeds/config, runs `make`, and uploads firmware. Triggered manually (`workflow_dispatch`) or by a `repository_dispatch` event.
- **`Update Checker`** (`.github/workflows/update-checker.yml`) — polls the upstream source for new commits and fires a `repository_dispatch` to trigger a fresh build. Scheduled cron is present but commented out; runs manually by default.

Build behavior is controlled by env vars at the top of `build-openwrt.yml`:

| Variable | Default | Meaning |
|---|---|---|
| `REPO_URL` | `https://github.com/coolsnowwolf/lede` | Source tree to build |
| `REPO_BRANCH` | `master` | Source branch |
| `UPLOAD_FIRMWARE` | `true` | Upload firmware dir as artifact |
| `UPLOAD_BIN_DIR` | `false` | Upload full `bin/` dir |
| `UPLOAD_RELEASE` | `false` | Publish a GitHub Release |
| `UPLOAD_COWTRANSFER` / `UPLOAD_WETRANSFER` | `false` | Mirror to file-transfer services |

## Customization points

- **`.config`** — the OpenWrt build config (device target + selected packages). Generate it locally with `make menuconfig` against the LEDE source, then commit it to the repo root. Not currently present.
- **`diy-part1.sh`** — runs *before* `feeds update`. Use it to add/uncomment feed sources (e.g. passwall, helloworld).
- **`diy-part2.sh`** — runs *after* `feeds update`. Use it for tweaks like changing the default LAN IP.
- **`files/`** (optional) — drop a `files/` dir in the repo root to bake extra files into the firmware rootfs.

## Usage

1. Generate a `.config` against the LEDE source and commit it to the repo root.
2. Edit `diy-part1.sh` / `diy-part2.sh` for any feed or build customizations.
3. Go to the **Actions** tab, select **Build OpenWrt**, and click **Run workflow**.
4. When the run finishes, download the firmware from the **Artifacts** section of the run (or from Releases if `UPLOAD_RELEASE=true`).

Optional secrets:

- `ACTIONS_TRIGGER_PAT` — PAT used by Update Checker to dispatch the build workflow.
- `TELEGRAM_CHAT_ID` / `TELEGRAM_BOT_TOKEN` — for the SSH-to-Actions debug step.

## Layout

```
.
├── .github/workflows/
│   ├── build-openwrt.yml     # main build pipeline
│   └── update-checker.yml    # upstream-source change detector
├── diy-part1.sh              # pre-feeds customization hook
├── diy-part2.sh              # post-feeds customization hook
└── LICENSE
```

## License

[MIT](LICENSE) — original work © [P3TERX](https://p3terx.com).
