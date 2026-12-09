# NOTORYX M9 releases

Firmware downloads for **NOTORYX M9**, independent firmware for the Elecrow
ThinkNode M9 handheld with the BLACKOUT interface. Two editions: NOTORYX
Core and NOTORYX Pro.

Downloads are on the [Releases](../../releases) page.

## Status

Test builds only. No build has been confirmed on a physical M9 yet, and the
mesh radio is not connected in the firmware yet. Only flash a spare unit you
can restore.

## Builds in each release

| Build | Edition | Screen and keyboard |
| --- | --- | --- |
| `core-dev` | Core | on, for bench testing |
| `pro-dev` | Pro | on, for bench testing |
| `core` | Core | off until the hardware is confirmed |
| `pro` | Pro | off until the hardware is confirmed |

- `factory.bin`: full image, flash at `0x0`
- `app.bin`: application only, flash at `0x10000`
- `SHA256SUMS.txt`: checksums for every file
