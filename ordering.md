# Ordering a V61 board at JLCPCB

## 1. Get the files

From the [v61 release](https://github.com/nliaudat/esp32_8ch_motor_shield/releases/tag/v61):

* `Gerber_61-451_2024-11-17_Y61.zip` : the PCB
* `BOM_61-451_61-451_2024-11-17.xlsx` : the parts
* `PickAndPlace_61-451_2024-11-17.csv` : the part positions (CPL)

## 2. Upload

Upload the Gerber file, enable PCB assembly, then upload the BOM and the CPL file. See the official [JLCPCB order guide](https://jlcpcb.com/help/article/54-How-do-I-place-an-order).

## 3. Expected warning

JLCPCB reports that some designators don't exist in the BOM file, for example:

`supermini-1, WROOM-LEFT1, WROOM-LEFT2, WROOM-RIGHT1, 5-12V-input, H1`

These are footprints and holes, not assembled parts. You can ignore the warning.

## 4. Check the preview before paying

* Keep the **USB-C** connector in the assembly: it is hard to solder by hand
* The ESP32 board is not included
* The ESP32 headers and the 5-12V input terminal are not assembled: solder them yourself if you need them
* The motor connectors (CN1 to CN8) may not be drawn in the preview ([discussion 83](https://github.com/nliaudat/esp32_8ch_motor_shield/discussions/83)): check that they are in the parts list
* If a part is out of stock, you can try generating a new BOM from the [EasyEDA project](https://pro.easyeda.com/editor#id=15bc77acaa4147fca2a36e92e8cc8681)

## 5. After delivery

Flash the latest [firmware](https://github.com/nliaudat/floor-heating-controller) and check [power](./power.md) before connecting valves.
