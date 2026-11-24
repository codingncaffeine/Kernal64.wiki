# Using Kernal64 in Emutastic

Emutastic is the easiest way to use Kernal64: it downloads the core by itself and has the Commodore 64 in its
library, with blank floppies, tapes and hard drives in a game's right-click menu.

## 1. Install Emutastic (1.9.5 or newer)

| System | Where |
| --- | --- |
| Linux | [Emutastic for Linux releases](https://github.com/codingncaffeine/Emutastic-For-Linux/releases/latest) (`.tar.gz` or `.deb`), or `emutastic-bin` on the AUR |
| Windows | [Emutastic releases](https://github.com/codingncaffeine/Emutastic/releases/latest) |
| macOS | [Emutastic for Mac releases](https://github.com/codingncaffeine/Emutastic-for-Mac/releases/latest) |

## 2. Get the Kernal64 core

Open **Preferences → Cores / Extras**, find **Kernal64** (system: Commodore 64) and download it. **Download All
Recommended** includes it too. Emutastic gets it from the [Kernal64 releases](https://github.com/codingncaffeine/Kernal64/releases/latest)
and updates it there.

## 3. Add the ROMs

Open **Preferences → System Files** and drop the C64's ROM files on it. The Commodore 64 entries list what is
needed: BASIC, KERNAL and the character set for everything, the 1541's two ROMs for disk images, and the CMD HD
boot ROM and utilities disk for hard drives. See [System files](System-files).

## 4. Play

- A **Commodore 64 BASIC** entry appears in the library once the ROMs are in: the machine at its READY prompt.
  Its right-click menu also downloads the original User's Guide and Programmer's Reference Guide.
- Import games like any other system: cartridges (`.crt`), programs (`.prg`, `.p00`, `.t64`), disks (`.d64`,
  `.g64`, `.nib`, `.m3u`) and tapes (`.tap`).
- In a game, your keyboard is the C64's keyboard. F10 closes the game and F11 switches fullscreen.

## Saving

- A game's right-click menu makes a **New Blank Floppy Disk**, **New Blank Tape** or **New Blank Hard Drive**
  (see [Drives and media](Drives-and-media)).
- Every game can also save to device 10, a folder on your computer (`SAVE"NAME",10`). In Emutastic's data folder
  it is `Saves/C64/<game> Drive` (`Saves/C64/Kernal64 Drive` for Commodore 64 BASIC).
