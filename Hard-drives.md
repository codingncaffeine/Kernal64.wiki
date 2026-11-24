# Hard drives

(How these compare with floppies and tapes: [Drives and media](Drives-and-media).)

Kernal64 has two kinds of hard drive for keeping your programs:

- **The CMD HD**, the SCSI hard drive CMD made for the Commodore 64, emulated as the whole
  machine it is: its own processor, its boot ROM and its DOS, on a disk image (`.dhd`).
  To the C64 it is a disk drive on the serial bus, **device 12**.
- **The folder drive**, a folder on your computer that the C64 sees as a disk, **device 10**.
  Not real Commodore hardware, but its files are ordinary files you can see and copy.

## The CMD HD

### What you need

In the system folder (Emutastic: Preferences → System Files):

- **The CMD HD boot ROM**, `cmd_hd_bootrom_v280.bin` (16 or 32 KB).
- **The CMD HD utilities disk**, a `.d64` or `.d81` under any name: the floppy that came with
  the drive, with the programs that set up a new drive. Only needed to make new drives.

  Its label is **HD UTILITIES** (copies are often named something like `cmd-hd-tools` or
  `HDUTILS`). What matters is what is on it: it must hold **CREATE SYS**, **REWRITE DOS**,
  **SYSTEM HEADER**, an **HDOS** file and **GEOS/HD**. Bigger collections of CMD utilities that
  include these work too. If the disk has HDOS 1.92, the drive gets DOS 1.92 (the last version
  CMD released); a disk with HDOS 1.82 and its matching SYSTEM HEADER works as well.

### Making a drive

**Emutastic:** right-click a Commodore 64 game (or *Commodore 64 BASIC*) → **New Blank Hard
Drive…**, pick a size from 20 MB to 1 GB, **Create**. It takes about 20 seconds for 20 MB and
about a minute for 1 GB. The drive belongs to that game and is there every time you start it.

**RetroArch:** the drive is the file `<content name>.dhd` in your save folder (`Kernal64.dhd`
when the core is started with no content), and the core option *CMD HD* must be on (it is by
default). Frontends make ready drives with the core's `kernal64_make_hard_drive` function.

A new drive is set up the way its owner would set up a real one, by the drive's own programs:
its DOS is installed, and the drive is divided into **partitions of 16 MB** (the largest a CMD HD
partition can be), all formatted and ready. Partition 1 is in use when the drive starts.

1 GB is the most the drive's DOS can reach on one disk, so that is the largest size offered.
For more room, use the folder drive, which has no size limit of its own.

Hard drives are not part of Emutastic's GitHub backup because they are too big. Copy the
`.dhd` file yourself if you want a backup.

### Everyday commands

All of these are typed at the BASIC `READY.` prompt.

| To | Type |
| --- | --- |
| List the current partition | `LOAD"$",12` then `LIST` |
| Save the program in memory | `SAVE"NAME",12` |
| Load a program | `LOAD"NAME",12` (then `RUN`) |
| Load a machine-language program | `LOAD"NAME",12,1` |
| Replace a file | `SAVE"@:NAME",12` |
| List the partitions | `LOAD"$=P",12` then `LIST` |
| Change to partition 2 | `OPEN15,12,15,"CP2":CLOSE15` |
| Delete a file | `OPEN15,12,15,"S:NAME":CLOSE15` |
| Rename a file | `OPEN15,12,15,"R:NEW=OLD":CLOSE15` |
| Read the drive's last message | in a program: `10 OPEN15,12,15:INPUT#15,A,B$,C,D:PRINTA;B$;C;D:CLOSE15` |

`00, OK` means the last command worked; changing partition answers `02, PARTITION SELECTED`.

## The folder drive

On by default as device 10 (core option *Folder drive*: 10, 9, 11 or off). Its folder is
`<content name> Drive` in the save folder (Emutastic: `Saves/C64/<game> Drive`), and each C64
file is a `NAME.prg` or `NAME.seq` file in it. The same commands as above work with `,10`:
`LOAD"$",10`, `SAVE"NAME",10`, `LOAD"NAME",10`, `SAVE"@:NAME",10`, and `S:` and `R:` on the
command channel. There is no size limit except your own disk's; a single file can be up to
64 KB, more than a C64 program can be. Partitions and fast loaders don't apply.

## More

- [Drive command](https://www.c64-wiki.com/wiki/Drive_command) on C64-Wiki explains the
  standard disk commands and how to send them from BASIC.
- The CMD HD's user's manual describes everything else the drive can do: subdirectories,
  emulation partitions for 1541, 1571 and 1581 disks, and the clock commands.
