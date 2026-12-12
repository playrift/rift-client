<p align="center">
  <img src=".github/rift-r.png" alt="Rift logo" width="160">
</p>

<h1 align="center">Rift Client</h1>

<p align="center">The desktop app for Rift: a living MMORPG universe, built by players like you.</p>

<p align="center">
  <a href="https://github.com/playrift/rift-client/releases/latest">Download</a> //
  <a href="https://playrift.co">Website</a> //
  <a href="https://playrift.co/download/">Download page</a>
</p>

<p align="center">
  <a href="https://discord.playrift.co"><img src=".github/discord.svg" alt="Join us on Discord" width="224"></a>
</p>

<p align="center">
  <img src=".github/rift-client-screenshot.png" alt="Rift Client at its sign-in screen" width="900">
</p>

**Rift is a free-to-play, player-built online RPG universe. Chop, fish, mine, quest, trade, and fight your way to max.**

Rift Client is the desktop app for Rift: a modern native desktop app, with HD & SD modes, and a plugin system. Join a
realm from Rift Client's realm list, make a character, and play. Rift Client runs on macOS, Windows and Linux.

- Website: https://playrift.co
- Download page: https://playrift.co/download/

## Download

Get the latest version from the [Releases](../../releases/latest) page, or from https://playrift.co/download/.

| Platform | File |
| --- | --- |
| macOS (Apple silicon) | `Rift-Client-<version>.dmg` |
| Windows (64-bit) | `Rift-Client-<version>-Setup.exe` |
| Linux (x86_64) | `Rift-Client-x86_64.AppImage` |

## Install

**macOS:** open the `.dmg` and drag **Rift Client** to Applications. Rift Client is not notarized yet, so the
first time you open it macOS may block it: open **System Settings > Privacy & Security**, find Rift Client, and
choose **Open Anyway**.

**Windows:** run the `Setup.exe`. It installs Rift Client for your user account only, with no admin rights
needed. If Windows SmartScreen warns you, choose **More info**, then **Run anyway**.

**Linux:** make the AppImage executable (`chmod +x Rift-Client-x86_64.AppImage`) and run it.

Rift Client keeps itself up to date: it checks for a new version each time it starts.

## Check your download

Each release lists the SHA-256 of every file in `SHA256SUMS`, signed with the Rift release key (`SHA256SUMS.sig`,
Ed25519). To check a file:

```sh
sha256sum -c SHA256SUMS --ignore-missing      # Linux
shasum -a 256 -c SHA256SUMS --ignore-missing  # macOS
```

## About this repository

This repository only publishes Rift Client releases. It holds no source code. News, help and support are at
https://playrift.co.

## Support

Questions, feedback and bug reports: [join us on Discord](https://discord.playrift.co).
