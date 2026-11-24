# Kernal64

A Commodore 64 emulator written from scratch, cycle-exact, shipped as a libretro core for
RetroArch and Emutastic.

Compared with VICE (3.9): `.nib` disk dumps load directly (VICE needs them converted to `.g64`); it
passes the same 1,176 test programs plus 16 that VICE fails; 157 of 165 chip-verified SID programs pass
(VICE: 143); and CMD hard drives come ready to use. Details in the
[README](https://github.com/codingncaffeine/Kernal64#what-sets-it-apart).

- [Emutastic](Emutastic): the easiest way to use Kernal64: installing Emutastic, getting the core, adding the ROMs
- [RetroArch](RetroArch): installing the core by hand until RetroArch lists it
- [System files](System-files): the ROMs the core needs, and where they go
- [Content](Content): cartridges, programs, disks, tapes, disk lists
- [Drives and media](Drives-and-media): tape, floppy, folder drive and hard drive: how each is made, what it is for
- [Hard drives](Hard-drives): the CMD HD, making a drive, everyday disk commands
- [Controls](Controls): joystick, paddles, mouse, light pen, keyboard, on-screen keyboard
- [Core options](Core-options): every option and what it selects
- [Test cartridges](Test-cartridges): the project's own cartridge tests, and why they can be trusted

## Saving your programs

The easiest place is **device 10**, the folder drive. It is on by default in every game and has
no size limit: `SAVE"NAME",10` saves, `LOAD"NAME",10` loads, and `LOAD"$",10` then `LIST` shows
what is there. The files land in a folder on your computer (see
[Drives and media](Drives-and-media#folder-drive)). Floppies, tapes and the CMD hard drive are
there too, when you want real Commodore media.

Building and the license are in the [README](https://github.com/codingncaffeine/Kernal64#readme).
