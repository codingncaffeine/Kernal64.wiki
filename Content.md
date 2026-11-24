# Content

- Cartridge files (`.crt`): plain 8K, 16K and Ultimax cartridges, the bank-switched
  hardware types 4, 5, 7, 8, 10, 15, 17, 18, 19, 21, 32, 53, 61 and 70 of the file
  format, and the freezer types 1, 3, 9 and 36 (both boards of type 36). What a type 32 cartridge writes to
  its flash chips is kept in save states, not yet from one session to the next. Other
  types are refused with a message.
- A freezer cartridge's button is Page Down on the keyboard and a click of the right
  stick (R3) on the RetroPad. Without such a cartridge it does nothing.
- Program files (`.prg`, `.p00`) and the first program of a `.t64` container: put into
  memory once the machine has booted, and started with `RUN`.
- Disk images (`.d64` with or without error bytes and with 35, 40 or 42 tracks, `.g64`,
  and `.nib` raw reads mounted directly, without converting them first) in drive 8, a 1541 emulated
  down to its read circuit and running its own DOS ROM: started with `LOAD"*",8,1` and
  `RUN`, as on the real machine. What the drive writes (SAVE, formatting, a game's saves)
  goes into a copy in the frontend's save folder (`<name>.g64`), which is loaded in place of
  the original next time; your own image file is never written.
- Tapes (`.tap`, versions 0 and 1) in the datasette: started with PLAY down, `LOAD` and `RUN`
  typed, turbo loaders included. PLAY / STOP, RECORD and rewind are actions you can put on
  any RetroPad button (see Controls); what the datasette records goes into a copy in the
  save folder (`<name>.tap`).
- Disk lists (`.m3u`, one image path per line) for software on several disks: swap with the
  frontend's disk control (eject, choose, insert); the DOS sees the change as it would on a
  real drive.
- A hard drive (`<content name>.dhd` in the save folder) puts a CMD HD on the bus as device 12:
  see [Hard drives](Hard-drives).
