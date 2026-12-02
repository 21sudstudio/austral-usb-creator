<p align="center">
  <img src="assets/austi-thumbs-up.webp" width="170" alt="Austi giving a thumbs up">
</p>

<h1 align="center">AUSTRAL USB CREATOR</h1>

<p align="center">
  <b>One USB key, and your Atari VCS takes off.</b><br>
  Make your Austral OS installation key, or an update key for a console already on Austral OS.<br>
  Free · Windows · Linux · macOS
</p>

<p align="center">
  <a href="https://21sudstudio.github.io/usb-creator/"><b>🌐 Website</b></a> ·
  <a href="https://github.com/21sudstudio/austral-usb-creator/releases/latest"><b>⬇️ Download</b></a>
</p>

---

## Three kinds of key

| Key | What it does | Drive |
|---|---|---|
| 🚀 **Simple key** | Installs Austral OS with the Store catalog | 16 GB or more, erased |
| 🎮 **Complete key** | The same, plus the game packs (free Atari games, games gifted to Austral OS) | 32 GB or more, erased |
| ✨ **Update key** | Copies an Austral OS update, nothing erased; the console offers it when plugged in | any USB drive with free space |

The tool does not include Austral OS itself: download the Austral OS files (key image, game packs, updates) from the [Austral OS page](https://21sudstudio.github.io/austral-os/#download), put them in one folder, and choose that folder in the app.

## Safe by design

- 🔍 **Everything checked**: only official images (their checksums carry the Austral OS signature), the image and packs against their checksums, the update against the Austral OS signature, then the drive is read back.
- 🛡️ **Your computer's disks are safe**: only USB and removable drives are listed.
- 🔐 **For the VCS only**: game packs and updates are encrypted, they only open on an Atari VCS.

## Download

Get the latest version on the [releases page](https://github.com/21sudstudio/austral-usb-creator/releases/latest). An installation key writes the whole drive and needs administrator rights; an update key does not.

| System | File | Starting it |
|---|---|---|
| **Windows** 10 / 11 | `AUSTRAL-USB-CREATOR-<version>-windows.zip` | Open `AUSTRAL-USB-CREATOR.exe` (Windows asks for the rights). Not signed yet: **More info** › **Run anyway**. |
| **Linux** x86-64 | `AUSTRAL-USB-CREATOR-<version>-linux-x86_64.tar.gz` | Installation key: `sudo -E ./AUSTRAL-USB-CREATOR` (complete key: `exfatprogs`). Update key: `./AUSTRAL-USB-CREATOR`. |
| **macOS** 11+, Apple silicon | `AUSTRAL-USB-CREATOR-<version>-macos-arm64.zip` | First time: **System Settings › Privacy & Security › Open Anyway**. Installation key: from Terminal with `sudo`. |

Each release has a `SHA256SUMS.txt` to check your download.

## Rufus, balenaEtcher?

For a simple key, yes: decompress `austral-installer-….img.zst` first (7-Zip with zstd support, or `zstd -d`), then write the `.img` with balenaEtcher, or with Rufus in DD mode. A complete key (game packs) and an update key need AUSTRAL USB CREATOR.

## Updating your console

1. Choose the folder holding `AUSTRAL-UPDATE`, then **Update key**, your drive, and **Copy the update**.
2. Plug the drive into the Atari VCS (dashboard open, no game running): the console shows the new version and its notes. Or go to **System › General Settings › System Updates**.
3. Press **A**. Do not unplug anything; the console restarts by itself at the end, your games, profiles and saves untouched.

## Licence

Free to use and to share unchanged, provided as is, without warranty: see [LICENSE](LICENSE).

---

<p align="center">
  Made by the Austral OS community. AUSTRAL USB CREATOR is not made by Atari; Atari and VCS are trademarks of their owners.
</p>
