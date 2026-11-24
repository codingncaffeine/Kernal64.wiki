# Using Kernal64 in RetroArch

Kernal64 is not in RetroArch's online core downloader yet, so it is installed by hand.

## Install the core

1. Download the zip for your system from the [releases](https://github.com/codingncaffeine/Kernal64/releases/latest):

   | System | File |
   | --- | --- |
   | Linux | `kernal64_libretro-linux-x86_64.zip` (Alpine and other musl systems: `...-linux-x86_64-musl.zip`) |
   | Windows | `kernal64_libretro-windows-x86_64.zip` |
   | macOS, arm64 | `kernal64_libretro-macos-arm64.zip` |
   | macOS, x86-64 | `kernal64_libretro-macos-x86_64.zip` |

2. In RetroArch, open **Settings → Directory** and note two folders: **Cores** and **Core Info**.
3. From the zip, copy the core (`kernal64_libretro.so`, `.dll` or `.dylib`) into the **Cores** folder, and
   `kernal64_libretro.info` into the **Core Info** folder.
4. Restart RetroArch.

## Add the ROMs

Copy the C64's ROMs into RetroArch's **System/BIOS** folder (also listed under Settings → Directory), or into a
`kernal64` folder inside it. The names do not matter; the core finds the files by their contents. See
[System files](System-files) for the list.

## Start it

- **A game:** Main Menu → **Load Core** → **Kernal64**, then **Load Content** and pick the file (`.crt`,
  `.prg`, `.d64`, `.g64`, `.nib`, `.tap`, `.m3u` ...).
- **BASIC, with nothing loaded:** Main Menu → **Load Core** → **Kernal64**, then **Start Core**.

## Where your files go

All of these are in RetroArch's **Saves** folder, named after the content (`Kernal64` when the core was
started with no content):

- what a disk or tape records: `<name>.g64`, `<name>.tap`
- the folder drive, device 10: the folder `<name> Drive`
- a CMD HD hard drive, device 12: `<name>.dhd`, if you put one there (see [Hard drives](Hard-drives))

## Settings

The core's options are under **Quick Menu → Core Options** while a game runs. See [Core options](Core-options).
The freezer button and the RetroPad's buttons are described on [Controls](Controls).
