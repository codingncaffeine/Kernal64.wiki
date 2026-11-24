# Drives and media

The Commodore 64 can keep programs on four kinds of storage in Kernal64. In BASIC each one
is a **device number**: `SAVE"NAME",8` saves to the floppy drive, `LOAD"NAME",12` loads from
the hard drive, and so on.

| | Tape | Floppy disk | Folder drive | Hard drive (CMD HD) |
| --- | --- | --- | --- | --- |
| Device | 1 (the default: `SAVE"NAME"`) | 8 | 10 | 12 |
| Real hardware | the Datasette | the 1541 | none: a folder on your computer | CMD's SCSI hard drive |
| Image file | `.tap` | `.d64`, `.g64` (and `.nib` to read) | a folder of `.prg` / `.seq` files | `.dhd` |
| Room | about as long as the tape | 664 blocks (about 170 KB) per disk side | your computer's disk | 20 MB to 1 GB, in 16 MB partitions |
| Speed | slow (minutes for a game) | the 1541's own speed | fast | fast |
| Needs | nothing | the 1541's two ROMs | nothing | the CMD HD boot ROM |

## Tape

The cheapest storage in the C64's day, and the way a lot of games were sold, especially in
Europe. `SAVE` and `LOAD` with no device number use it. Tapes load slowly, as on the real
machine; the *Fast loading* option speeds that up while a tape moves.

**Making one (Emutastic):** right-click a C64 game → **New Blank Tape…**, or in a running game,
the overlay's cog → **New Blank Tape**. The tape becomes its own library entry. A blank tape goes
in with RECORD and PLAY down, ready for `SAVE`.

**Typical use:** games that came on tape, and saving small programs the way most C64 owners did.

## Floppy disk

The 1541 disk drive, emulated down to its read circuit and running Commodore's own DOS: the
storage most C64 software used. Disks need the 1541's two ROMs in the system folder.

**Making one (Emutastic):** right-click a C64 game → **New Blank Floppy Disk…**, or in a running
game, the overlay's cog → **New Blank Floppy Disk**. The disk comes formatted, with the name you
give it, as its own library entry.

**Typical use:** almost everything: games (many with fast loaders, which work because the drive
is the real thing), multi-disk software (swap disks with the frontend's disk control), and your
own programs and data files. What a disk saves goes into a copy in the save folder; your
original image file is never written.

## Folder drive

A folder on your computer that the C64 sees as a disk: **the default place to save, on in every
game as device 10, with no size limit** beyond your computer's own disk. It is not real
Commodore hardware, so fast loaders and disk-copying tricks don't work with it. Its files are
ordinary files you can look at, back up, or add to from outside the emulator.

**Making one:** nothing to make. The first `SAVE"NAME",10` creates the folder:
`<content name> Drive` in the save folder. In Emutastic that is `Saves/C64/<game> Drive`; for the
*Commodore 64 BASIC* entry, which starts with no content, it is `Saves/C64/Kernal64 Drive`.

**Putting your own files in:** copy `.prg` files (programs) or `.seq` files (data files) into that
folder. You can create the folder yourself, with exactly that name, before saving anything. Other
files in it are left alone and not shown to the C64. One file can be up to 64 KB, more than a C64
program can be.

**Commands:** `LOAD"$",10` lists it, `SAVE"NAME",10` and `LOAD"NAME",10` save and load,
`SAVE"@:NAME",10` replaces, and `S:` (delete) and `R:` (rename) work on the command channel as
on a disk (see [Hard drives](Hard-drives#everyday-commands)). The core option *Folder drive* moves it
to device 9 or 11, or turns it off.

**Typical use:** keeping the programs you write, and moving files between the C64 and your
computer.

## Hard drive (CMD HD)

The SCSI hard drive CMD made for the Commodore 64, emulated as the whole machine it is: its own
processor, its boot ROM and its DOS. Fast, big, and divided into partitions that each work like a
large disk.

**Making one (Emutastic):** right-click a C64 game → **New Blank Hard Drive…**, pick a size. It
needs the CMD HD boot ROM and utilities disk in System Files. The drive belongs to that game.

**Typical use:** a large, real-hardware library for one setup, such as the BASIC entry, a
programming environment, or software made for CMD drives. See [Hard drives](Hard-drives) for the
commands.

## Which one?

- Playing a game: whatever it came on (a `.d64` or `.tap`), nothing to make.
- Writing your own programs: the **folder drive** is the simplest; a **floppy** if you want a
  disk image you can share or use on other emulators and real hardware.
- A lot of storage that behaves like real hardware: the **hard drive**.
