# Wiring extensions

The pins below come from the [floor-heating-controller](https://github.com/nliaudat/floor-heating-controller) board packages. Check them against your own configuration, and against the [EasyEDA project](https://pro.easyeda.com/editor#id=15bc77acaa4147fca2a36e92e8cc8681), before wiring.

## Pins used by the firmware

| Function | ESP32-WROOM | ESP32-C3 supermini |
|---|---|---|
| Shift register data, clock, latch | GPIO16, 5, 17 | GPIO21, 10, 20 |
| BEMF inputs (4) | GPIO36, 39, 34, 35 | GPIO0, 1, 3, 4 |
| OneWire | GPIO23 | GPIO6 |
| Status LED | GPIO2 | GPIO8 |

## Pins left for extensions

* **ESP32-WROOM** : GPIO18, 19, 32, 33, and I2C on GPIO21 (SDA), 22 (SCL). The optional SSD1306 display uses the I2C pins.
* **ESP32-C3 supermini** : very few. GPIO5 and 7. GPIO2 and 9 are strapping pins, so avoid them.

Do not use GPIO12 on the ESP32-WROOM.

## Options

None of these have been tested on this board.

| Extension | Needs | Notes |
|---|---|---|
| CAN bus | 2 pins and a transceiver | [discussion 89](https://github.com/nliaudat/esp32_8ch_motor_shield/discussions/89). Check cable length and speed |
| LoRa (UART module) | 2 pins | [discussion 85](https://github.com/nliaudat/esp32_8ch_motor_shield/discussions/85) |
| Ethernet (W5500, SPI) | 6 pins, ESP32-WROOM only | Short PCB traces required, loose dupont wires are [not suitable](https://esphome.io/components/ethernet/). [discussion 79](https://github.com/nliaudat/esp32_8ch_motor_shield/discussions/79) |

Ethernet is not planned on the board itself. Contributions are welcome.
