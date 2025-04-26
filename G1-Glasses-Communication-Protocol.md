# G1 Glasses Communication Protocol

Based on Even OS 1.5.0

| ID | Command (HEX) | Category | Direction | Description | Parameters | Examples |
|----|--------------|----------|-----------|-------------|------------|----------|
| 1 | 0x6E 0x74 | System | APK -> Glasses | Firmware Request | None | `6E 74` |
| 2 | 0x4D 0xFB | System | APK -> Glasses | Initialization Command | None | `4D FB` |
| 3 | 0x27 0x00 | System | APK -> Glasses | Wear Detection Control | 1 byte: enable (0/1) | Disable: `27 00`<br>Enable: `27 01` |
| 4 | 0x03 0x0A | System | APK -> Glasses | Silent Mode Control | None | `03 0A` |
| 5 | 0x23 0x72 | System | APK -> Glasses | Quick Restart | None | `23 72` |
| 6 | 0x18 | System | APK -> Glasses | Clear Screen | None | `18` |
| 7 | 0x25 | Status | Bidirectional | Heartbeat | 6 bytes:<br>- size (1)<br>- seq (1)<br>- fixed (1)<br>- type (1)<br>- seq (1) | `25 06 01 00 04 01` |
| 8 | 0x2C | Status | APK -> Glasses | Battery Query | 1 byte: platform<br>0x01: Android<br>0x02: iOS | `2C 01` |
| 9 | 0x2C 0x66 | Status | Glasses -> APK | Battery Response | 1 byte: level (0-100) | 100%: `2C 66 64` |
| 10 | 0x01 | Config | APK -> Glasses | Brightness Control | 2 bytes:<br>- brightness (0-63)<br>- autoLight (0/1) | 50% Manual: `01 1F 00`<br>Auto: `01 00 01` |
| 11 | 0x0B | Config | APK -> Glasses | Head Angle | 2 bytes:<br>- angle (0-60)<br>- fixed (0x01) | 30°: `0B 1E 01` |
| 12 | 0x0E | Config | APK -> Glasses | Microphone Control | 1 byte: enable (0/1) | Enable: `0E 01`<br>Disable: `0E 00` |
| 13 | 0x04 | Config | APK -> Glasses | Apps Whitelist | JSON data (chunked) | See Whitelist JSON example |
| 14 | 0x4E | Display | APK -> Glasses | Text/TextWall | 9 byte header + text data:<br>- seq (1)<br>- total pkgs (1)<br>- current pkg (1)<br>- status (1)<br>- pos (2)<br>- page info (2) | `4E 01 03 00 71 00 00 00 01 + "Hello"` |
| 15 | 0x15 | Display | APK -> Glasses | Bitmap Transfer | First chunk:<br>4 byte address + data<br>Other chunks: data only<br>Max 194 bytes/chunk | `15 00 00 1C 00 00 [data]` |
| 16 | 0x16 | Display | APK -> Glasses | Bitmap CRC | 4 bytes: CRC32 value | `16 [4 bytes CRC]` |
| 17 | 0x4B | Display | APK -> Glasses | Notifications | JSON structure (chunked)<br>Max 176 bytes/chunk | See Notification JSON example |
| 18 | 0xF5 0x02 | Sensor | Glasses -> APK | Head Up Event | None | `F5 02` |
| 19 | 0xF5 0x03 | Sensor | Glasses -> APK | Head Down Event | None | `F5 03` |
| 20 | 0xF1 | Sensor | Glasses -> APK | Audio Data | 201 bytes:<br>- seq (1)<br>- LC3 data (200) | `F1 01 [200 bytes audio]` |


## Additional Command Details

### 14 (0x4E) - Text Format
- Header: 9 bytes
  - byte[0] = 0x4E (command)
  - byte[1] = sequence number
  - byte[2] = total packages
  - byte[3] = current package
  - byte[4] = screen status (0x71 = new content + text show)
  - byte[5,6] = character position
  - byte[7] = current page
  - byte[8] = total pages

### 15 (0x15) - Bitmap Format 
- Maximum chunk size: 194 bytes
- Fixed address: 0x00 0x1C 0x00 0x00
- Requires end command (0x20 0x0D 0x0E)
- Requires CRC32 after transfer

### 17 (0x4B) - Notification Format 
- Structured JSON with:
  - msg_id
  - type
  - app_identifier
  - title
  - subtitle
  - message
  - time_s
  - date
  - display_name

### 20 (0xF1) - Audio 
- Format: LC3 codec
- Frame size: 200 bytes
- Requires PCM decoding

## Important Notes

1. **Connection**: Device uses two Bluetooth channels (Left and Right) that must be connected for full functionality.

2. **Sequencing**: Several commands use sequence numbers to ensure correct packet ordering.

3. **Chunking**: Long commands (like text and images) are split into chunks due to BLE limitations.

4. **Heartbeat**: System maintains active connection with heartbeats every 15 seconds.

5. **Microphone**: Requires periodic reactivation every 30 minutes to stay active.