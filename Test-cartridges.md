# Test cartridges

The repository has its own test cartridges, written for this project. They run on any
emulator that takes `.crt` files, and should run on the real hardware of each type (we
have not done that).

- `tests/carts/banks.s` checks a bank-switched cartridge type from inside the cartridge.
  One source is assembled once per bank and per hardware type (3, 4, 5, 7, 10, 15, 17,
  18, 19, 21, 53, 70). Every bank holds the same code and its own number at a fixed address, so the code
  goes on running when the bank under it changes, and it can ask each bank who it is.
  What would switch the ROM away from under itself runs from RAM. It walks every bank
  through the type's register, then that type's extras: the second window, the off
  switch and the RAM that shows behind it, switches made by a read, a cartridge's own
  RAM in its halves, a register that locks or hides itself, and for type 10 the
  512-cycle timer from both sides (still on after 300 cycles, off after 700). Type 3's
  last step is its freeze button (NMI at once, the GAME line seven cycles later).
- `tests/carts/flash.s` checks type 32's two flash chips. It runs from one chip and works
  on the other: identifier codes, which address bits count in a command, a command at
  the wrong address, programming a byte, a refused 0-to-1, sector erase, an erase called
  off in its time-out, an erase put on hold and resumed, chip erase. `-D STRICT=1` adds
  checks taken from the chip's data sheet: status bits while busy, and reading and
  programming other sectors while an erase is on hold.

- `tests/carts/freezer.s` checks the freeze of types 1, 9 and 36. The test harness
  presses the cartridge's button when the program reaches a label. It checks that the
  freeze comes through the NMI vector with bank 0 where the vectors are; through the IRQ
  vector when the NMI line is already held low; not at all while both are blocked, also
  not on the two write cycles of a subroutine call; and late, once the CPU takes an
  interrupt again. Types 1 and 9: the cartridge's RAM in the freeze. Type 36: the button
  as a readable bit, the bit that switches the function off, the bit that takes the
  cartridge out of the memory map. This one needs a harness that can press the button
  at an address (`k64run --freeze-pc`), so VICE is not asked.

A cartridge reports one byte to `$D7FF`: 0 for a pass, otherwise the number of the check
that failed. That is the register of VICE's debug cartridge (`x64sc -debugcart` exits
with the value); `banks.s` also writes `CART PASS` into screen memory.

Why the result can be trusted:

- The same chips are also packed under another type's header, where the check has to
  fail at a named step (`tests/carts/expected.txt`).
- VICE reports the same value as this core on every line (`K64_CARTS_REF=1`), except
  where it departs from the flash chip's data sheet and where a step needs the button
  pressed at a chosen moment; those lines record its value.
- For each rule of our implementation a deliberately planted fault turns a line red.
- Type 36's freeze is also compared with real cartridges: `tools/freezer.sh` runs the
  freeze test program of the VICE test suite and compares what it finds, byte by byte,
  with the dumps people saved with that program on five cartridges of both boards.

`tools/carts.sh` builds and runs them all. It needs only Python 3: `tools/k64asm.py` is
the assembler, `tools/mkcrt.py` packs the images into `.crt` files (in `scratch/carts/`).
