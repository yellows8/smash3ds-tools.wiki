Structure of the 0xD8-byte [Amiibo](http://3dbrew.org/wiki/Amiibo) NFC AppData:
* 0x0 u32: Required game-version, currently 0.
* 0x4 u32: Unknown
* 0x8 u8: Fighter appearance, 0-based. When an invalid value is used, smash uses value0 instead.
* 0x9 4 u8s: These 4 bytes control each of the specials, starting at the first byte: neutral, side, up, and down. This is 0-based: in-game 1 == 0x0, and so on. When a value is invalid, value0 is used instead.
* 0xd 4 u8s: These control the bonus effects. When a value is invalid, no effect is used at all. 0xff is the value smash stores here when no effect is selected for this slot.
* 0x11 s16: Little-endian displayed(not used in-game?) attack value (for example, 14 == "Attack + 14")
* 0x13 s16: Little-endian displayed(not used in-game?) defense value
* 0x15 s16: Little-endian displayed(not used in-game?) speed value
* 0x7c u32(?): Data here seems to control the level somehow, etc.

The AppData *itself* doesn't contain any checksum/CRC at all.

The level value is clamped to 50. The attack/defense/speed values are clamped to 200(that is, using 0x7F7F for those would result in value 200 being displayed).

Overwriting all but the first 0x4-bytes with 0x7F/0xFF via memory writes doesn't cause any smash-3ds v1.0.5 crashes at all. Doing the same except with random data and with actually writing to the Amiibo NFC tag, doesn't cause any crash either.
