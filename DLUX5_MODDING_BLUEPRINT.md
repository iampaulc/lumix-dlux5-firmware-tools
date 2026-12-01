# Panasonic Lumix DMC-DLUX5 - Reverse Engineering & Modding Blueprint

- **Firmware**: `DL5__V20.bin` (v2.00, 16254464 bytes)
- **MD5**: `0f333d2149fce1749da00f9471c21c19` (verified)
- **SHA-256**: `da08cc67e5284f220613b750db84817f5d81220775c8813a31206714bf5aad1b`
- **SDRAM VMA**: `0x77880000`
- **Ghidra 12.2 C**: **13,538 functions** (99.84% clean, 575,801 lines, 13.90 MB)

## Partitions (15)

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
| `10` | `osddata` | `0x7e0600` | `0x200000` (2048 KB) | `0x00888000` |
| `11` | `packfile` | `0x9e0600` | `0x580000` (5632 KB) | `0x00aa4000` |
| `12` | `ninsho_fc1` | `0xf60600` | `0x4000` (16 KB) | `0x011b4000` |
| `13` | `ninsho_fc2` | `0xf64600` | `0x18000` (96 KB) | `0x011b8000` |
| `14` | `avchd_info` | `0xf7c600` | `0x4000` (16 KB) | `0x011d4000` |

## X-Ray Scan

```text
=== LUMIX FIRMWARE X-RAY: DL5 v2.00 ===
Partitions: 15
Program VMA (detected): 0x77880000
Free Code Cave (0xFF) : 0x546124..0x557fff (71.7 KB)
  DMC-          -> 0x3c1ba0:"DMC-GF1"
  .upd          -> 0x3fea2b:"A:\\DL5e.upd", 0x3fea36:"A:\\DL5.upd"
  .AHX          -> 0x3fea3f:"\\DL5.AHX", 0x3fea49:"\\DL5E.AHX"
  FIRMWARE.BIN  -> 0x3d2211:"B:\\FIRMWARE.BIN", 0x3d2221:"A:\\FIRMWARE.BIN"
  ROMDATA.BIN   -> 0x3d21f3:"wB:\\ROMDATA.BIN", 0x3d2202:"A:\\ROMDATA.BIN"
  SETUP.ADJ     -> 0x39f017:"wB:\\SETUP.ADJ", 0x39f025:"A:\\SETUP.ADJ"
  .RAW          -> 0x39d171:".RAW", 0x3d7848:".RAW", 0x3d7c5b:".RAW"
  AVCHD         -> 0x38bc64:"wAVCHD_ROOT", 0x38c349:"w\\PRIVATE\\AVCHD", 0x38c350:"\\AVCHD"
OSD Magic / Battery   : 0x12345678 / lockout @ 0x105c70
```
