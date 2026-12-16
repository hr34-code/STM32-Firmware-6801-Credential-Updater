# STM32 Firmware 6801 Credential Updater

**Credits: HR34 & The DIY Daddy**

A simple browser-based tool for a specific inspected STM32 firmware BIN layout.

## Features
- Mobile and desktop browser UI.
- Reads current username and password from the selected BIN.
- Supports 16-byte passwords and shorter passwords NUL-padded to 16 bytes.
- Validates expected field offsets and CR/NUL terminators.
- Previews the output filename; replaces the old username in the filename with the new username.
- Patches a copy, verifies output fields, and downloads a separate BIN.
- Original firmware is never overwritten; no files or credentials are uploaded.

## Expected layout
- Password: offset `0x3771`, width 16 bytes, followed by `0D 00`.
- Username: offset `0x3783`, width 8 bytes, followed by `0D 00`.

## Use
Open `index.html` in a modern browser, choose the compatible BIN, confirm detected credentials, enter the new credentials, check the output filename preview, then choose **Patch & Download BIN**.

## Limitations and safety
This is a byte-level patcher for one inspected firmware layout, not a universal STM32 updater. It does not recalculate CRC/checksum, signatures, encryption, secure-boot metadata, or verify device login. A successful patch does not prove the device will boot or accept the new credentials. Keep an original backup and a tested recovery method. Use only on devices and firmware you own or are authorized to service.

No license is included. Add a license only if you own or have permission to license all project code and assets.
