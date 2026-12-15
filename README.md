# YARG Career Studio — downloads

**YARG Career Studio** is a free Windows app that builds **career modes for [YARG](https://github.com/YARC-Official/YARG)** from the songs you already have. You lay out chapters, songs and unlock requirements; the app creates a `.preset` that YARG imports, and you play the career inside YARG.

It **does not modify YARG** and never touches your YARG profiles, saves or settings.

**[⬇ Download the latest version](https://github.com/MatDevBR/yarg-career-studio-releases/releases)** · [Source code, full guide and screenshots](https://github.com/MatDevBR/yarg-career-studio) · *[Português](https://github.com/MatDevBR/yarg-career-studio/blob/main/README.pt-BR.md)*

![Campaign shelf](https://raw.githubusercontent.com/MatDevBR/yarg-career-studio/main/docs/images/en/estante.png)

## What you can do

- **Build your own career:** drag songs from your library into chapters, set how many stars unlock the next one, pick the menu art. Optional AI help, including the chatbot you already use.
- **Relive classic game careers:** recreate the career of 21 Guitar Hero and Rock Band games (plus Stage Tour) with the songs you have, and see how much of each one your library covers.
- **Find missing charts (optional, off by default):** search community charts on Chorus Encore and install the one you pick. Nothing downloads without your click.
- **Campaign shelf:** your campaigns with covers and a Play button that opens YARG.

![Game Careers](https://raw.githubusercontent.com/MatDevBR/yarg-career-studio/main/docs/images/en/carreiras.png)

## Install

**Requirements:** Windows 10 or 11 (64-bit) and YARG installed (tested on YARG Nightly b4472).

From the [latest release](https://github.com/MatDevBR/yarg-career-studio-releases/releases), download one of:

- **Installer** (`YARG-Career-Studio-Setup-<version>.exe`): installs for your user only, no admin rights, updates itself.
- **Portable** (`YARG-Career-Studio-<version>-portable.exe`): a single file, no installation, no self-update.

The executables are **not signed**, so Windows SmartScreen may warn you the first time: click **More info › Run anyway**. Each release lists SHA-256 checksums in `SHA256SUMS.txt`.

## Quick start

1. **In YARG:** Settings › File Management › **Export Songs** (creates `songs.json`).
2. **In Career Studio:** import that file under **Library**.
3. Build a career in the editor, or pick one under **Game Careers**.
4. Click **Export .preset**.
5. **In YARG:** Settings › Presets › Career Presets › **Import**, then play.

The interface is available in English and Brazilian Portuguese (Settings › Idioma / Language).

## Notes

- Alpha software: back up anything you care about and report problems in the [code repository's issues](https://github.com/MatDevBR/yarg-career-studio/issues).
- Unofficial fan project, not affiliated with YARC. No music, charts or game art are included.
- This repository holds only the installers. The code is at [yarg-career-studio](https://github.com/MatDevBR/yarg-career-studio) (MIT, with some files under LGPL-3.0).
