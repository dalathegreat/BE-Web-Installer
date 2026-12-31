# Board configurations

Board configuration files for the images that take one, by release and image type:
`<release>/<type>/`. The installer lists the files of the release an image comes from
under the board name and pin layout each file gives, such as
`Waveshare ESP32-S3-RS485-CAN - Triple battery`, and writes the chosen one together
with the firmware.

- `<release>/unified_esp32s3/` - for the `UnifiedESP32-S3_<n>M` images of that release.
- `<release>/unified_esp32/` - for its `UnifiedESP32_<n>M` images.

Each image is offered the files whose `board.flash_mb` is at least the flash size it is
built for, `_16M` for 16 MB, and the files that give none.

The release workflow of the Battery-Emulator repository copies them from its
`web_data/board-config/`, which documents the format, when it publishes a release, so
they are not edited here. `board-config-schema-1.json` is the schema they follow and is
not listed as a board.
