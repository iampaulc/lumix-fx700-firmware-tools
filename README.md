# Panasonic Lumix DMC-FX700 - Full Firmware Reverse Engineering, Decompilation & Modding Toolkit

Complete reverse engineering and full **Ghidra MN103S C decompilation (13,765 functions / 599,503 lines of C)** for the **Panasonic Lumix DMC-FX700** (v1.10, MN103S / AM33, uITRON RTOS), powered by our universal **[open-camera-firmware](https://github.com/iampaulc/open-camera-firmware)** (`lumix_fw_tool.mjs`).

## Highlights

- **Firmware Format (UPD `encMode=1`)**:
  - Stream cipher: **MT19937** + plaintext bit-parity index skip.
  - MD5: `c07ef6d2261f502158e2e37f3a630987`.
  - SHA-256: `cee9d30330f133a0f16a768b014a8e1e8bed22e4a9b4e41c19e36fb9fb2baa13`.
- **Full C Decompilation Included (`decompiled/fx700_program_all.c`)**:
  - `01_program.bin` mapped at exact SDRAM execution base **`0x7b800000`** (`mn10300:LE:32:default`).
  - **13,765 functions** decompiled (**99.82% clean**, **599,503 lines of C**, ~14.53 MB) + searchable index (`decompiled/functions_index.txt`).

---

## Repository Structure

| Path | Description |
| :--- | :--- |
| `lumix_fw_tool.mjs` | Universal zero-dependency CLI ([open-camera-firmware](https://github.com/iampaulc/open-camera-firmware)) |
| `decompiled/fx700_program_all.c` | Full Ghidra 12.2 C decompilation of `01_program.bin` (`@0x7b800000`) |
| `decompiled/functions_index.txt` | Address, size, and name index of all discovered functions |
| `FX700V11.bin` | Official v1.10 firmware image |
| `FX700_MODDING_BLUEPRINT.md` | Memory map, SDRAM base & modding targets |
| `HANDOFF.md` | Quick-start guide to resume modding on any PC |
| `ghidra_scripts/ExportAllC.java` | Headless Ghidra 12.x C export script |

---

## Quick Usage

```bash
node lumix_fw_tool.mjs wrap-elf decrypted_partitions/01_program.bin fx700_program.elf auto
```
