# qnotes

**Encrypted Markdown notes that sync between your own devices — even without a server.**

qnotes works offline, syncs directly between the devices you pair, and encrypts everything end
to end before it leaves a device. Optional backup and relay servers only ever store ciphertext.

**[Website](https://qnotes-7as.pages.dev/)** ·
**[Download](https://github.com/org-qnotes/qnotes/releases/latest)** ·
**[Send feedback](https://github.com/org-qnotes/qnotes/issues/new/choose)** ·
**[Licences](licenses/README.md)**

## What it does

- **Local-first.** Write, search, browse history and resolve conflicts while offline.
- **Private by design.** Notes, attachments and device sessions are encrypted on your devices.
  There is no telemetry.
- **Peer-to-peer sync.** Paired devices sync over the local network, public or Tailscale
  addresses, or an optional encrypted relay.
- **Pair with a short code.** Phones scan a QR code shown by a computer, then both devices
  confirm the same short code.
- **Optional backups.** Any enrolled device can offer itself as a backup; dedicated archive
  servers are optional and never see your notes.
- **Comfortable writing.** Live-preview Markdown, tables, task lists, maths, code highlighting,
  footnotes, callouts, wiki links, Vim keys, sheets and drawings.

## Downloads

Every release is published on the [Releases page](https://github.com/org-qnotes/qnotes/releases)
and on the [website](https://qnotes-7as.pages.dev/#download).

| Platform | Download |
| --- | --- |
| Windows (x86_64) | `Notes-Portable-windows-x86_64.exe` |
| macOS (Apple silicon) | `Notes-Portable-macos-arm64.dmg` |
| Linux (x86_64) | `Notes-Portable-linux-x86_64` |
| Android 8+ | `Notes-Android-arm64.apk` |
| iPhone | [TestFlight](https://testflight.apple.com/join/2HUJ89cc) |
| Server (backup / relay) | `docker run -d -p 7700:7700 -v qnotes-archive:/data ghcr.io/org-qnotes/notes` |

Open the desktop app (on Linux, mark the file executable first). Choose **Install and reopen**
to install it for your account, or **No, don’t ask again** to run in place.
To install later, use **Settings → About → Install Notes**.

`SHA256SUMS` covers the published files. Windows SmartScreen and macOS Gatekeeper may
ask for confirmation the first time.

## Feedback and bugs

[Open an issue](https://github.com/org-qnotes/qnotes/issues/new/choose) for bugs, ideas and
questions. Please never paste recovery words, QR codes or invitation links: they are secrets
that give access to your notes. Security problems go through
[private reporting](https://github.com/org-qnotes/qnotes/security/advisories/new) instead.

## Licence

qnotes is licensed under either of [MIT](LICENSE-MIT) or [Apache-2.0](LICENSE-APACHE), at your
option. It is built on open-source components listed with their licences in
[licenses/](licenses/README.md).

The source repository is not public yet. This repository holds releases, licences and the issue
tracker.
