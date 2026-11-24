# Controls

Each player picks a device in the frontend's controls menu: **Joystick** (the default),
**Paddles**, **Mouse (1351)** or **Light pen** (control port 1 only). Player 1's device is in
control port 2 unless the `kernal64_joyport` option says port 1; player 2's is in the other.

- Joystick: the D-pad or the left stick. Paddles: the left stick turns paddle X, the right
  stick paddle Y; the fire button is paddle X's button, A is paddle Y's. With paddles for
  both players, player 2's left stick turns the second paddle of player 1's port. Mouse:
  Commodore's 1351 in its proportional mode, the left button is fire and the right one is up.
  Light pen: point at the picture; the trigger is the pen's button (on the up line).
- The RetroPad's buttons, by default: B fire, X SPACE, L2 RUN/STOP, R2 RETURN, Select the
  on-screen keyboard, R3 the freezer button. Each button has a `kernal64_pad_*` option that
  makes it any C64 key or one of: fire, repeating fire, joystick up, on-screen keyboard,
  datasette PLAY / STOP, RECORD, rewind, freezer button, swap the joystick ports.
- The on-screen keyboard is the C64's own layout. D-pad moves, B presses the key, X is SPACE,
  Start is RETURN, Y is SHIFT LOCK, A moves the keyboard to the other half of the picture.
  SHIFT, C= and CTRL stay down until the next key.
- The host keyboard is the C64 keyboard by position; Page Up is RESTORE.
- The drive's activity light is the frontend's LED 0.
- Save states hold everything a replay needs: the disk's surface and which disk is in the
  drive, the tape, the mouse's position and the on-screen keyboard. So rewind, run-ahead and
  netplay come out the same across a SAVE.
