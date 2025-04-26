## Table A: APK Commands (APK → Glasses)
| ID | Command (HEX) | Name | Sequence | Parameters | Expected Response (ID) | Parameter Example |
|----|--------------|------|----------|------------|----------------------|------------------|
| A01 | 0x6E 0x74 | Firmware Request | Init-1 | None | G01 | N/A |
| A02 | 0x4D 0xFB | Initialize | Init-2 | None | None | N/A |
| A03 | 0x2C 0x01 | Battery Query | Keep-2 | Android: 0x01, iOS: 0x02 | G02 | `01` for Android |
| A04 | 0x25 | APK Heartbeat | Keep-1 | [seq][00][04][seq] | G03 | `01 00 04 01` |
| A05 | 0x4E | Text Display | Display-1 | seq(1), chunks(1), index(1), status(1), pos(2), page(2) + text | G04 | `01 01 00 71 00 00 00 01 "Text"` |
| A06 | 0x15 | Bitmap Transfer | Display-2 | First chunk: addr(4) + data, Other chunks: data only | G05 | First: `00 1C 00 00 [data]` |
| A07 | 0x16 | Bitmap CRC | Display-3 | CRC32 (4 bytes) | G06 | `12 34 56 78` |
| A08 | 0x0E 0x01 | Mic Enable | Audio-1 | Enable: 0x01, Disable: 0x00 | G07 | `01` to enable |
| A09 | 0x18 | Clear Screen | Display-4 | None | None | N/A |
| A10 | 0x01 | Brightness | Config-1 | level(0-63), auto(0/1) | None | `3F 01` (max, auto) |
| A11 | 0x0B | Head Angle | Config-2 | angle(0-60), level(1) | None | `1E 01` (30°) |
| A12 | 0x03 0x0A | Silent Mode | Init-4 | None | None | N/A |
| A13 | 0x27 0x00 | Wear Detection | Init-3 | Enable: 0x01, Disable: 0x00 | None | `00` to disable |
| A14 | 0x23 0x72 | Quick Restart | System-1 | None | None | N/A |
| A15 | 0x04 | Whitelist | Config-3 | total(1), index(1) + JSON | None | `{"app":{"list":[...]}}` |
| A16 | 0x4B | Notifications | Display-5 | total(1), index(1) + JSON | None | `{"ncs_notification":{...}}` |

## Table G: Glasses Commands/Events (Glasses → APK)
| ID | Command (HEX) | Name | Sequence | Data Format | Response To (ID) | Data Example |
|----|--------------|------|----------|-------------|------------------|--------------|
| G01 | [undocumented] | Firmware Info | Init-R1 | [Unknown] | A01 | [Unknown] |
| G02 | 0x2C 0x66 | Battery Level | Keep-R2 | Battery percentage (0-100) | A03 | `64` (100%) |
| G03 | 0x25 | Glasses Heartbeat | Keep-R1 | ACK byte | A04 | `25` |
| G04 | 0x4E [0xC9] | Text Success | Display-R1 | Success: 0xC9 | A05 | `C9` |
| G05 | [success/fail] | Bitmap Success | Display-R2 | Status code | A06 | [Unknown] |
| G06 | [success/fail] | CRC Success | Display-R3 | Status code | A07 | [Unknown] |
| G07 | 0xF1 | Audio Stream | Audio-R1 | seq(1) + LC3 data(200) | A08 | `01 [LC3 audio bytes]` |
| G08 | 0xF5 0x02 | Head Up Event | Event-1 | None | None (Event) | N/A |
| G09 | 0xF5 0x03 | Head Down Event | Event-2 | None | None (Event) | N/A |
| G10 | 0x2C 0x66 | Battery Update | Event-3 | Battery percentage (0-100) | None (Event) | `32` (50%) |

## Sequence Groups:
1. **Init-**: Initialization sequence
2. **Keep-**: Connection keepalive
3. **Display-**: Display operations
4. **Audio-**: Audio operations
5. **Config-**: Configuration commands
6. **System-**: System operations
7. **Event-**: Asynchronous events

## Notes:
1. Parameter sizes in parentheses are in bytes
2. JSON data is chunked into 176-byte pieces
3. Bitmap data must be 1-bit BMP format
4. LC3 audio uses 200-byte packets
5. All values in examples are in hexadecimal