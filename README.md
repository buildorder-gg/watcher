<div align="center">

# Build Order Watcher

**The small desktop app that syncs your Age of Empires II games to [buildorder.gg](https://buildorder.gg).**

Written in Rust · ~2 MB · no runtime to install

</div>

---

## What it does

You install it once. It sits in the background, watches your Age of Empires II: Definitive
Edition save folder, and uploads each new game a few seconds after the match ends.

That's it. No manual upload, no file picker, no browser tab to keep open.

Your games then appear on [buildorder.gg](https://buildorder.gg), scored against the build
order you're practising.

## Why it's small

The client is a single native binary written in Rust — no Electron, no bundled browser, no
Node runtime. It idles at a few megabytes of RAM and does nothing until a new replay appears
in your save folder.

That also means it starts instantly with Windows or your desktop session, and stays out of
the way while you play.

## Install

Download the installer for your platform from the **Settings** page of
[buildorder.gg](https://buildorder.gg), or from the
[latest release](https://github.com/buildorder-gg/watcher/releases/latest).

| Platform | Format | What it sets up |
|---|---|---|
| Windows | `.exe` installer | Start Menu entry, uninstaller, starts with Windows |
| Linux | `.deb` (amd64 / arm64) | User service, menu entry, icon |

> macOS is not shipped yet — the build needs an Apple SDK that is not part of the
> release pipeline. It will appear in the app's Settings once it is.

After installing, open the app once and pair it with your account — it opens your browser,
you click **Authorize**, done.

## What it reads

Only your Age of Empires II save folder:

- **Windows** — `%USERPROFILE%\Games\Age of Empires 2 DE\<steam-id>\savegame`
- **Linux** — `~/.local/share/Steam/steamapps/compatdata/813780/pfx/drive_c/users/steamuser/Games/Age of Empires 2 DE/<steam-id>/savegame`

Flatpak, Snap and additional Steam libraries are detected too. Nothing else on your machine
is touched. Games are uploaded to your own account and are private by default.

## Uninstall

- **Windows** — Settings → Apps → Build Order Watcher → Uninstall
- **Linux** — `sudo apt remove buildorder-watcher`

## Troubleshooting

**My games don't show up.** Check that the app is running (tray/menu icon), and that the
save folder above exists and contains `.aoe2record` files. If you play from a different
Steam library, point the app at the right folder:

```bash
buildorder-watcher run --dir "~/Games/Age of Empires 2 DE/<steam-id>/savegame"
```

**I need to re-pair.** Run `buildorder-watcher pair` — it reopens the browser flow.

**Where are the logs?** The app logs to stderr, with no log file:

- **Linux** — `journalctl --user -u buildorder-watcher -f`
- **Windows** — run `buildorder-watcher start -v` from a terminal to see them

`buildorder-watcher status` prints the local state (paired or not, last sync, pending files).

## About this repository

This repository is the **download channel** for the client: it hosts the installers
attached to each release, and nothing else. The source code is not published here.

Every release is built from a pinned Rust toolchain in Docker, so the binaries are
reproducible from one release to the next.

## License

The client is distributed under the MIT license — see [LICENSE](LICENSE).