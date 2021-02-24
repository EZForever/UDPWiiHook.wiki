UDPWiiHook uses a extended version of Dolphin's UDPWii protocol, which is backward compatible with the original. Here documents both protocols, for a easier future reference.

### General notes

- The most relible UDPWii doc I could find is [a random post on Dolphin Forums][original_doc], which unfortunately contains errors when compared with actual Dolphin source code. Helpful still, kudos to da_petcu21.
- **Any multi-byte integer in a UDPWii packet is in network byte order**, which is different from most common platforms.
- **`Float`s are actually 32-bit signed integers** - they are scaled by a factor of `1024 * 1024` and kept only the integral part.
- UDPWiiHook extensions are highlighted with a *italic* font.

### Data packet

After each given interval (33ms in case of UDPMote), a Data packet is sent from UDPWii apps to Dolphin.

#### Header

Exists in every Data packet.

| Offset | Length | Type | Description
| - | - | - | -
| 0 | 1 | Byte | Signature; should be 0xde
| 1 | 1 | [\[Flags\]][flags_attribute] Byte| [Header flags](#header-flags); mark which data chunks exist in this packet
| 2 | ? | ? | Data chunks

#### Header flags

Flags mark which data chunks exist in this packet.

NOTE: Data chunks are ordered by their bit offset, with no padding bytes in place of a missing chunk.

| Bit No. | Value | Description
| - | - | -
| 0 | 1 | [Acceleration](#acceleration-data-chunk)
| 1 | 2 | [Buttons](#buttons-data-chunk)
| 2 | 4 | [IR](#ir-data-chunk)
| 3 | 8 | [Nunchuk](#nunchuk-data-chunk)
| 4 | 16 | [Nunchuk acceleration](#nunchuk-acceleration-data-chunk)
| 5 | 32 | [*Acceleration timestamp*](#acceleration-timestamp-data-chunk)
| 6 | 64 | [*Gyroscope*](#gyroscope-data-chunk)

#### Acceleration data chunk

| Offset | Length | Type | Description
| - | - | - | -
| 0 | 4 | Int32 | Accelerometer X axis
| 4 | 4 | Int32 | Accelerometer Y axis
| 8 | 4 | Int32 | Accelerometer Z axis
| 12 | - | - | Data chunk ends

#### Buttons data chunk

The whole Buttons data chunk is a unsigned 32-bit (`UInt32`, 4 bytes) bitfield. Definitions for each bit are as follows, with 1 for pressed.

| Bit No. | Value | Description
| - | - | -
| 0 | 1 | Key 1
| 1 | 2 | Key 2
| 2 | 4 | Key A
| 3 | 8 | Key B
| 4 | 16 | Key +
| 5 | 32 | Key -
| 6 | 64 | Key Home
| 7 | 128 | Key Up
| 8 | 256 | Key Down
| 9 | 512 | Key Left
| 10 | 1024 | Key Right
| 11 | 2048 | Key "SK" (Sync button?)

#### IR data chunk

IR coordinates in a UDPWii packet has its origin at the bottom-left corner of the screen, with `(1.0, 1.0)` at the top-right corner.

These coordinates are absloute; meaning that they just tell the current position Wiimote is pointing at, no fancy delta calculations.

| Offset | Length | Type | Description
| - | - | - | -
| 0 | 4 | Float | IR X position
| 4 | 4 | Float | IR Y position
| 8 | - | - | Data chunk ends

#### Nunchuk data chunk

*TODO*

#### Nunchuk acceleration data chunk

*TODO*

#### *Acceleration timestamp data chunk*

*TODO*

#### *Gyroscope data chunk*

*TODO*

### Broadcast packet

A Broadcast packet is sent periodically for each free Wiimote slot by Dolphin to 255.255.255.255 to announce it's presence.

| Offset | Length | Type | Description
| - | - | - | -
| 0 | 1 | Byte | Signature; should be 0xdf
| 1 | 2 | UInt16 | Random numbers; should be unique per-Wiimote
| 3 | 1 | Byte | Slot number (0-3)
| 4 | 2 | UInt16 | UDP port number for clients to send Data packets to
| 6 | 1 | Byte | Length of the display name
| 7 | ? | Byte[] | The display name; length given above

[original_doc]: https://forums.dolphin-emu.org/Thread-patch-udpwii-use-iphone-as-wiimote-new-nunchuck-and-ir-support
[cemuhook-protocol]: https://github.com/v1993/cemuhook-protocol
[flags_attribute]: https://docs.microsoft.com/en-us/dotnet/api/system.flagsattribute

