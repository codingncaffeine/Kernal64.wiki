# System files

The core needs the machine's own ROMs, which are not included. Put them in the frontend's
system folder (or a `kernal64` folder inside it); Emutastic: Preferences → System Files.

| File | What it is | Needed for |
| --- | --- | --- |
| `basic.901226-01.bin` | BASIC | everything |
| `kernal.901227-03.bin` | KERNAL (a combined 16 KB BASIC + KERNAL image also works) | everything |
| `characters.901225-01.bin` | character set | everything |
| `1541-c000.325302-01.bin`, `1541-e000.901229-05.bin` | the 1541 disk drive's DOS (a combined 16 KB image also works) | disk images; without them drive 8 is off |
| `cmd_hd_bootrom_v280.bin` | the CMD HD's boot ROM, 2.80 (16 KB, or a 32 KB image holding it twice) | [hard drives](Hard-drives) |
| the CMD HD's utilities disk, a `.d64` or `.d81` (any name) | the floppy that came with the CMD HD, with the programs that set up a new drive (see [Hard drives](Hard-drives#what-you-need)) | making new hard drives (not for using one) |

Files are recognized by their contents, not their names.
