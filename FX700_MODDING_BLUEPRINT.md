# Panasonic Lumix DMC-FX700 - Reverse Engineering & Modding Blueprint

- **Firmware**: `FX700V11.bin` (v1.10, 17122816 bytes)
- **MD5**: `c07ef6d2261f502158e2e37f3a630987` (verified)
- **SHA-256**: `cee9d30330f133a0f16a768b014a8e1e8bed22e4a9b4e41c19e36fb9fb2baa13`
- **SDRAM VMA**: `0x7b800000`
- **Ghidra 12.2 C**: **13,765 functions** (99.82% clean, 599,503 lines, 14.53 MB)

## Partitions (16)

| # | Name | File Offset | Size | Flash Address |
| :--- | :--- | :--- | :--- | :--- |
| `00` | `boot` | `0x600` | `0x4000` (16 KB) | `0x00000000` |
| `01` | `program` | `0x4600` | `0x558000` (5472 KB) | `0x00010000` |
| `02` | `storage` | `0x55c600` | `0x0` (0 KB) | `0x00600000` |
| `03` | `eep_ow_a` | `0x55c600` | `0x2000` (8 KB) | `0x00600000` |
| `04` | `eep_ow_b` | `0x55e600` | `0x2000` (8 KB) | `0x00604000` |
| `05` | `eep_adj` | `0x560600` | `0x3000` (12 KB) | `0x00608000` |
| `06` | `eep_fix` | `0x563600` | `0x5000` (20 KB) | `0x0060b000` |
| `07` | `history` | `0x568600` | `0x10000` (64 KB) | `0x00610000` |
| `08` | `opedata` | `0x578600` | `0x28000` (160 KB) | `0x00620000` |
| `09` | `osdover` | `0x5a0600` | `0x240000` (2304 KB) | `0x00648000` |
| `10` | `osddata` | `0x7e0600` | `0x280000` (2560 KB) | `0x00888000` |
| `11` | `packfile` | `0xa60600` | `0x580000` (5632 KB) | `0x00b88000` |
| `12` | `ninsho_fc1` | `0xfe0600` | `0x4000` (16 KB) | `0x01298000` |
| `13` | `ninsho_fc2` | `0xfe4600` | `0x1c000` (112 KB) | `0x0129c000` |
| `14` | `frame_pack` | `0x1000600` | `0x50000` (320 KB) | `0x012b8000` |
| `15` | `avchd_info` | `0x1050600` | `0x4000` (16 KB) | `0x01308000` |

## X-Ray Scan

```text
=== LUMIX FIRMWARE X-RAY: FX700 v1.10 ===
Partitions: 16
Program VMA (detected): 0x7b800000
Free Code Cave (0xFF) : 0x5460d0..0x557fff (71.8 KB)
  DMC-          -> 0xff10:"DMC-FX700", 0x3e9934:"DMC-GF1"
  .upd          -> 0x4521f7:"A:\\FX700e.upd", 0x452204:"A:\\FX700.upd"
  .AHX          -> 0x45220f:"\\FX700.AHX", 0x45221b:"\\FX700E.AHX"
  FIRMWARE.BIN  -> 0x3f9f09:"B:\\FIRMWARE.BIN", 0x3f9f19:"A:\\FIRMWARE.BIN"
  ROMDATA.BIN   -> 0x3f9eeb:"{B:\\ROMDATA.BIN", 0x3f9efa:"A:\\ROMDATA.BIN"
  SETUP.ADJ     -> 0x3c45f3:"{B:\\SETUP.ADJ", 0x3c4601:"A:\\SETUP.ADJ"
  .RW2          -> 0x41f416:".RW2", 0x45231c:".RW2"
  .RAW          -> 0x41f41c:".RAW", 0x452316:".RAW"
  AVCHD         -> 0x3b1108:"{AVCHD_ROOT", 0x3b17ed:"{\\PRIVATE\\AVCHD", 0x3b17f4:"\\AVCHD"
OSD Magic / Battery   : 0x12345678 / lockout @ 0x104136
```
