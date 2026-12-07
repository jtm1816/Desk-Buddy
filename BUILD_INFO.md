# Forecast radar and satellite cloud build

Built December 7, 2026 with Arduino-ESP32 3.3.12.

- Target: `esp32:esp32:jczn_2432s028r:PartitionScheme=huge_app`
- Program storage: 1,385,835 / 3,145,728 bytes (44%)
- Static RAM: 67,236 / 327,680 bytes (20%)
- ST7789 240x320 BGR, XPT2046 touch, 3 MB application layout
- Observed precipitation in quarter-hour slots over two hours, followed by up to two hours of HRRR forecast frames
- Latest NOAA GOES cloud layer beneath observed precipitation
- Compilation succeeded, and the device owner confirmed uploading this build.

The [application firmware](firmware/deskbuddy-radar-st7789-app.bin) belongs at **0x10000** on the existing matching 3 MB layout. See [SETUP.md](SETUP.md) for source upload instructions and [SHA256SUMS](SHA256SUMS) for the binary checksum.
