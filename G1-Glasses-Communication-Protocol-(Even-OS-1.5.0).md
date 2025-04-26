
## Table A: APP Commands (APP → Glasses)
| ID | Command (HEX) | Name | Parameters | Expected Response (ID) | Parameter Examples |
|----|--------------|------|------------|----------------------|-------------------|
| A01 | 0x6E 0x74 | Firmware Request | None | G01 | N/A |
| A02 | 0x4D 0xFB | Initialize | None | None | N/A |
| A03 | 0x2C <type> | Battery Query | type: Android(0x01), iOS(0x02) | G02 | `01`, `02` |
| A04 | 0x25 <seq><00><04><seq> | APK Heartbeat | seq: 0-255 | G03 | `01 00 04 01`, `FF 00 04 FF` |
| A05 | 0x4E <header><text> | Text Display | header: seq(1), chunks(1), index(1), status(1), pos(2), page(2) | G04 | `01 01 00 71 00 00 00 01 "Text"` |
| A06 | 0x15 <header><data> | Bitmap Transfer | header: First(addr[4]), Other(none) | G05 | First: `00 1C 00 00 [data]`<br>Other: `[data]` |
| A07 | 0x16 <crc32> | Bitmap CRC | crc32: 4 bytes | G06 | `12 34 56 78` |
| A08 | 0x0E <state> | Mic Enable | state: enable(0x01), disable(0x00) | G07 | `01`, `00` |
| A09 | 0x18 | Clear Screen | None | None | N/A |
| A10 | 0x01 <level><auto> | Brightness | level: 0-63, auto: 0/1 | None | `3F 01` (max, auto)<br>`20 00` (mid, manual) |
| A11 | 0x0B <angle><level> | Head Angle | angle: 0-60, level: 1 | None | `1E 01` (30°)<br>`3C 01` (60°) |
| A12 | 0x03 0x0A | Silent Mode | None | None | N/A |
| A13 | 0x27 <state> | Wear Detection | state: enable(0x01), disable(0x00) | None | `01`, `00` |
| A14 | 0x23 0x72 | Quick Restart | None | None | N/A |
| A15 | 0x04 <header><json> | Whitelist | header: total(1), index(1) | None | `01 00 {"app":{"list":[...]}}` |
| A16 | 0x4B <header><json> | Notifications | header: total(1), index(1) | None | `01 00 {"ncs_notification":{...}}` |

## Table G: Glasses Commands/Events (Glasses → APP)
| ID | Command (HEX) | Name | Data Format | Response To (ID) | Data Examples |
|----|--------------|------|-------------|------------------|---------------|
| G01 | [undocumented] | Firmware Info | [Unknown] | A01 | [Unknown] |
| G02 | 0x2C 0x66 <level> | Battery Response | level: 0-100 | A03, None | `64` (100%)<br>`32` (50%)<br>`0A` (10%) |
| G03 | 0x25 | Heartbeat Response | None | A04 | N/A |
| G04 | 0x4E <status> | Text Response | status: success(0xC9), fail(0xXX) | A05 | `C9`, `00` |
| G05 | <command> 0xC9 | Sucess Response |  | A06, A07 |   |
| G06 | <command> 0x00 | Fail Response |   | A06, A07 |   |
| G07 | 0xF1 <seq><data> | Audio Stream | seq: 0-255, data: LC3(200) | A08 | `01 [LC3 data]` |
| G08 | 0xF5 <pos> | Head Position Event | None | None (Event) | 0x02 UP, 0x03 Down |

## Notes:
1. Command format uses <> to denote parameter fields
2. Parameter sizes in parentheses are in bytes
3. JSON data is chunked into 176-byte pieces
4. Bitmap data must be 1-bit BMP format
5. LC3 audio uses 200-byte packets
6. All values in examples are in hexadecimal
7. Initialization sequence: A01 → A02 → A13 → A12 (when required)