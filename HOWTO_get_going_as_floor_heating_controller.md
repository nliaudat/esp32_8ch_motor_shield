# Fabrication of your PCB Controller and Enclosure

Before you are purchasing a given release of `esp32_8ch_motor_shield` controller
board, please have a look inside the [`Images`](./imgs) folder. You
should prefer to order the latest stable release-version (V61, see [board versions](./versions.md)). To allow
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

Just to give you an idea, the following pictures show the top and bottom cases suitable for version 57, which has RJ11 openings and does not match the screw terminals of version 58 and later. For V61, see the community case in [box/v60](./box/v60).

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

- DC valves rated 3.3V or 5V should work. **Never use 12V motors or apply 12V to the motor outputs.**
  By default the V61 motors run on 3.3V. Running them on 5V needs a board modification (cut the 3.3V link and connect the 5V input to the motor supply), discussed in [issue 84](https://github.com/nliaudat/esp32_8ch_motor_shield/issues/84) and [discussion 88](https://github.com/nliaudat/esp32_8ch_motor_shield/discussions/88).
  :warning: After this modification the input voltage goes straight to the motor drivers: **power the board with 5V only.**

  As example, the "Equiva Model N" is a 3v3 valve that works

- <img src="./imgs/homatic_ip.png" width=110px> Floor Heating Actuator:
  [`HmIP-VDMOT`](https://de.elv.com/homematic-ip-stellantrieb-motorisch-fuer-fussbodenheizung-hmip-vdmot-153309).
  <img src="./imgs/HmIP-VDMOT.jpg" height=240px>
  - Pricing: approx 15$ each
  - Please consult [VDMOT wiring](./VDMOT_wiring.md) document, that explains
    how to cut and connect the RJ11 equipped cables.

## Order via JLPCB

Before you can place an order, you have to register or login to your
JLPCB account. Please read our [ordering guide](./ordering.md) and the official JLPCB order guide:
[How to place an Order](https://jlcpcb.com/help/article/54-How-do-I-place-an-order).

* The PCB can be ordered **with chips assembled** at JLPCB
  Pricing: approx 5.8$/unit.
* ESP32-WROOM-32D
  Pricing: approx 3.8$

## Power

:warning: **Use a board without mains input (V61).** Older versions with an on-board AC (mains) power module are deprecated and unsafe: do not order or build them. Tape is not adequate mains insulation.

### Board input

* DC only: USB-C, or the 5-12V screw terminal. **5V is recommended** (12V makes the regulators run hot, and is not allowed after the 5V motor modification)
* Any suitable certified AC/DC adapter can be used

### Motor outputs

* V61 uses TC118S drivers: 2.4V to 7.2V, up to 1.5A
* Older boards use L9110S drivers, with much lower limits (6.5V, about 100mA)
* Use 3.3V or 5V motors only
