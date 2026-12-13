# Fabrication of your PCB Controller and Enclosure

Before you are purchasing a given release of `esp32_8ch_motor_shield` controller
board, please have a look inside the [`Images`](./imgs) folder. You
should prefer to order the latest stable release-version (v59 or later). To allow
generic cabling to valve actuators, the controller board did exchange
the former RJ11 plugs in favor of screw terminals since
[version 58](./imgs/v58_rev_1.49.jpg).

It is possible to link multiple boards via the [**shift reg out pins**](./shiftregOut.md).
The ready to go board can be produced for less than 30$.

<img src="./imgs/screw_terminals.PNG">

## Enclosures / Controller Cases

Have a look at the [`Boxing`](./box) directory. You will find 3D
printable models (STL files), to print out working cases for supported
`esp32_8ch_motor_shield` controllers.

Just to give you an idea, the following pictures show the top and bottom cases suitable for version 57, which has RJ11 openings and does not match the screw terminals of version 58 and later. For version 60, see the [v60 case](./box/v60).

<img src="./box/box-V57rev-1.48/img/topCase3dModelwithWagoAndAntenna - real photo.jpg">
<img src="./box/box-V57rev-1.48/img/bottomCase3dModel - model.png">

If you are unfamiliar with the 3D Printing, have a look at
[3D Printing Overview](https://3dprinting.com/what-is-3d-printing)
to get an idea on how it works. You may use your own 3D printer or make
use of a commercial service.

## Supported valves

You may choose from the list of following supported valves to control your floor heating circuits:

- [`DIY proportional valves`](https://github.com/nliaudat/floor-heating-proportional-valve):
  This is a standalone valve which do not need a controller. You can run it without the ESP-C3 board, but the distance sensor will not work.
  <img src="./imgs/Proportional_Valve.gif" height=380px>
  - Pricing: approx 8.8$ each

- All DC valve from range 3V3 to 12V should work.
  The motor voltage must match your valve, and how to set it depends on your board version: check the schematic of your [release](https://github.com/nliaudat/esp32_8ch_motor_shield/releases). Never exceed 12V.

  :warning: The "5V jumper + 3.3V cutout" modification ([v1.4 picture](./imgs/v1-4.png)) applies to the old v1.4 board only. Do not apply it to later boards.

  As example, the "Equiva Model N" is a 3v3 valve that works

- <img src="./imgs/homatic_ip.png" width=110px> Floor Heating Actuator:
  [`HmIP-VDMOT`](https://de.elv.com/homematic-ip-stellantrieb-motorisch-fuer-fussbodenheizung-hmip-vdmot-153309).
  <img src="./imgs/HmIP-VDMOT.jpg" height=240px>
  - Pricing: approx 15$ each
  - Please consult [VDMOT wiring](./VDMOT_wiring.md) document, that explains
    how to cut and connect the RJ11 equipped cables.

## Order via JLPCB

Before you can place an order, you have to register or login to your
JLPCB account. Please consult the official JLPCB order guide:
[How to place an Order](https://jlcpcb.com/help/article/54-How-do-I-place-an-order).

* The PCB can be ordered **with chips assembled** at JLPCB
  Pricing: approx 5.8$/unit.
* ESP32-WROOM-32D
  Pricing: approx 3.8$

## Power

:warning: **Use a board without mains input (v59 or later).** Older versions with an on-board AC (mains) power module are deprecated and unsafe: do not order or build them. Tape is not adequate mains insulation.

### Board input

* DC only: USB-C, or 5V to 12V DC
* Any suitable certified AC/DC adapter can be used

### Motor outputs

* L9110S drivers: **12V absolute limit for this project**
* 800mA continuous current output capability per channel
* peak current capability up to 2.0A
