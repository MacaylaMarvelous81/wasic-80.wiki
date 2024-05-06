## VRAM
In `tic80.h`, VRAM is represented by a struct, `VRAM`. `FRAMEBUFFER` is a pointer to the VRAM  
at address 0.

See [TIC-80 Wiki > RAM > VRAM](https://github.com/nesbox/TIC-80/wiki/ram#vram) for more
information.

### Cursor
In `tic80.h`, the Cursor is represented by an `int8_t` in VRAM, `MOUSE_CURSOR`. The
[TIC-80 Wiki > RAM > Mouse Cursor](https://github.com/nesbox/TIC-80/wiki/ram#mouse-cursor)
lists the possible values.

Although the Cursor is represented as an `int8_t` in `tic80.h`, the TIC-80 core uses the
Cursor differently. The Cursor is defined in VRAM like so:

```c
struct {
#if RETRO_IS_BIG_ENDIAN
    u8 system:1;
    u8 sprite:7;
#else
    u8 sprite:7;
    u8 system:1;
#endif
} cursor;
```

This means 7 of the bits are used to represent the `sprite`, and the remaining bit indicates
whether this Cursor is a `system` Cursor or not. If `system` is set, the Cursor will use a
system sprite instead of a sprite from the cart. 128 is the first unsigned integer to set the
8th bit, which is why system cursors start at 128. Note that because the `MOUSE_CURSOR` in
`VRAM` in `tic80.h` is signed, the 8th bit represents whether the integer is positive or
negative, so all of the system cursors will be negative, and all of the sprite cursors in the
cart will be positive.