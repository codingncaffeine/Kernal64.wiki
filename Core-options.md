# Core options

| Option | Values (default first) | What it selects |
| --- | --- | --- |
| `kernal64_model` | `auto`, `pal`, `pal-new`, `pal-old`, `ntsc`, `ntsc-new`, `ntsc-old` | The video chip: automatic (PAL unless the content's file name says NTSC, `(USA)` or `(Japan)`), 6569R3, 8565, 6569R1, 6567R8, 8562, 6567R56A |
| `kernal64_cia` | `6526`, `8521` | The CIA generation |
| `kernal64_sid` | `6581`, `8580` | The SID chip |
| `kernal64_sid_noise_pulse` | `drains it`, `leaves it alone` | 6581 only. Real 6581s differ in what noise combined with pulse does to the noise generator: on most it empties it within a few cycles, on some it does not |
| `kernal64_border` | `full`, `small`, `none` | How much of the border is shown |
| `kernal64_fast_loading` | `auto`, `off`, `2x`, `4x` | While a tape or the 1541 loads, the machine runs faster with the sound muted, and at real speed again as soon as loading stops. Auto: 4x when the computer has room for it, else 2x |
| `kernal64_drive8` | `on`, `off` | A 1541 as drive 8 on the serial bus (needed for disk images) |
| `kernal64_keyboard` | `symbolic`, `positional` | Symbolic: a key types the symbol printed on it (US layout). Positional: the keys are where the C64's own keys are |
| `kernal64_folder_drive` | `10`, `9`, `11`, `off` | The folder drive's device number (a folder of this computer as a disk, see [Hard drives](Hard-drives#the-folder-drive)) |
| `kernal64_hard_drive` | `auto`, `off` | The CMD HD: on when the content has a hard drive (see [Hard drives](Hard-drives)); takes effect when content is loaded |
| `kernal64_joyport` | `2`, `1` | The control port player 1's device is in |
| `kernal64_pad_b` ... `kernal64_pad_start` | `none`, `fire`, `turbo`, `up`, `keyboard`, `tape_play`, `tape_record`, `tape_rewind`, `freeze`, `swap`, `key_*` | What each RetroPad button does (see [Controls](Controls)) |
