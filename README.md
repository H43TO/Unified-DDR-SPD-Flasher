# Unified DDR Flasher

A USB programmer for memory modules, with a Windows app and a command line. It reads,
edits and writes the SPD of DDR4 and DDR5 modules and works on the DDR5 parts beside it:
the PMIC, the registering clock driver, the clock driver and the temperature sensors. It is
made for repair shops and overclockers.

![The Unified DDR Flasher](device.jpg)

I design and build the hardware and write the firmware and the app myself. The boards ship
from Hungary.

## What it does

- SPD: read, write and verify the whole image on DDR4 and DDR5, and read, set and clear
  the write protection. The app decodes every field and checks the CRC.
- SPD Wizard: build or edit a DDR4 or DDR5 image field by field, XMP and EXPO profiles
  included, with a check against the JEDEC limits before you write.
- PMIC (DDR5): read and write registers, watch voltages, currents and power live, burn the
  vendor blocks, find a lost vendor password and change it. PMIC5000, 5010, 5020, 5030,
  5100, 5120 and 5200.
- Sideband (DDR5): read and decode the RCD, the CKD, the temperature sensors and the SPD
  hub.
- Dump files open without a board connected, and `.thp` dumps open directly.
- Every operation is also a command, with text, JSON or hex output and exit codes for
  scripts.

## Supported memory

| | DDR4 | DDR5 |
| --- | :-: | :-: |
| SPD read, write, verify | yes | yes |
| SPD write protection | yes | yes |
| SPD Wizard | yes, with XMP 2.0 | yes, with XMP 3.0 and EXPO |
| PMIC | no PMIC on DDR4 | yes |
| Sideband: RCD, CKD, sensors, hub | - | yes |
| Module types | SO-DIMM, UDIMM, RDIMM | SO-DIMM, UDIMM, RDIMM, CUDIMM, CSODIMM, MRDIMM, HUDIMM |

## Boards

| Board | Takes | Price |
| --- | --- | --- |
| Main board | DDR4 and DDR5 SO-DIMM | 175 USD |
| UDIMM extension board | DDR4 and DDR5 UDIMM | 25 USD |
| RDIMM extension board | DDR4 and DDR5 RDIMM | 75 USD |

The main board is the programmer: it plugs into USB and has the two SO-DIMM sockets. An
extension board has no logic of its own. It connects to the main board with a ribbon
cable and adds the sockets for its module size, so it always needs a main board.

The RDIMM extension board has a USB-C socket of its own. A DDR5 RDIMM takes its main
supply at 12 V, and the board makes that from this second USB supply.

![UDIMM extension board with the main board](dev_full.jpg)

## Ordering

Orders go through the order form:

https://forms.gle/vz8tUEaKHuVNVAe67

I answer with a PayPal money request, so give the email address of the PayPal account you
pay from. The full shipping address comes later, when the package is ready to go out.

I ship from Hungary, usually with DHL. Shipping, import duties and taxes are paid by the
buyer.

Questions: h43to.code@gmail.com

## The app

![The app, SPD tab](app_spd.png)

The app is one file, `Unified-DDR-Flasher.exe`, for Windows 10 and 11. It needs no
installer and no runtime. Download it from the Releases page of this repository, together
with the firmware file `UDF_fw.uf2`.

1. Plug the board in. Windows installs the serial driver by itself.
2. Start the app. On the Device Config tab pick the board's port and press Connect.
3. On the SPD tab pick the module's address and press Read SPD.
4. Save the dump before you change anything. Writing that dump back undoes every change.

To update the firmware, open Device Config, Advanced..., Update Firmware... and pick
`UDF_fw.uf2`. On a board that does not start, hold BOOTSEL while plugging it in and copy
the file to the drive named RPI-RP2.

## Command line

Started with arguments, the same file is the command line.

```
Unified-DDR-Flasher.exe --help
Unified-DDR-Flasher.exe ping --auto-detect
Unified-DDR-Flasher.exe scan --auto-detect --output-format json
Unified-DDR-Flasher.exe spd read 50 --port COM4 --out module.bin
Unified-DDR-Flasher.exe spd parse-file module.bin
Unified-DDR-Flasher.exe spd write 50 --port COM4 --in module.bin
Unified-DDR-Flasher.exe spd verify 50 --port COM4 --in module.bin
Unified-DDR-Flasher.exe pmic measure 48 --port COM4 --output-format json
```

`--auto-detect` uses the first Unified DDR Flasher it finds. `--reconnect-timeout 30`
waits up to 30 seconds for the port to come back when the cable drops in the middle of a
command.

| Exit code | Meaning |
| :-: | --- |
| 0 | Success |
| 1 | Device not found, or no answer |
| 2 | I2C or SPD error |
| 3 | Verification failed |
| 4 | CRC error |
| 5 | Write error |
| 6 | Bad arguments |

## If something does not work

The board does not answer: check that the cable carries data and that no other program
holds the COM port. A board that shows up as the drive RPI-RP2 is waiting for firmware.

Errors that come and go: clean the module's contacts and seat it again, and with an
extension board check that the ribbon connector sits fully in its socket.

"CRC FAIL" on a module that works: some XMP and EXPO kits leave the factory with a
checksum the standard does not expect. If the decoded timings look right, the app can
recalculate it.

## Thanks

To [@edlf](https://github.com/edlf) and to NWR
([NorthWestRepair](https://www.youtube.com/@northwestrepair)), who backed the project
early and gave detailed feedback; NWR's channel shows the device in use.

These projects came first and shaped parts of this one:
[SPD-Reader-Writer](https://github.com/1a2m3/SPD-Reader-Writer),
[DDR4XMPEditor](https://github.com/integralfx/DDR4XMPEditor) and
[DDR5SPDEditor](https://github.com/edlf/DDR5SPDEditor).

## License

If you want to use any of the proprietary components in a way the licence does not
cover, such as commercial redistribution, OEM integration or contract manufacturing, ask
me.

(c) 2026 H43TO. All other rights reserved.
