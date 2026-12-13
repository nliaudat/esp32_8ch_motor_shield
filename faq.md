# FAQ (V61)

### Can one channel drive several actuators?

No. A channel has not enough power for several valves, and the endstop cannot be detected for more than one motor ([discussion 78](https://github.com/nliaudat/esp32_8ch_motor_shield/discussions/78)). One temperature sensor can however serve several channels.

### How do I get more than 8 channels?

Use a second board. The simplest way is a complete second board with its own ESP32. A second shield without ESP32 can also be chained through the [shift register outputs](./shiftregOut.md) ([discussion 90](https://github.com/nliaudat/esp32_8ch_motor_shield/discussions/90)).

### Can I power the board from 12V?

The 5-12V input accepts it, but the regulators run hot and unexplained reboots have been reported ([issue 84](https://github.com/nliaudat/esp32_8ch_motor_shield/issues/84)). A 12V to 5V buck converter is preferable. **Never** use 12V if you modified the board for 5V motors. See [power](./power.md).

### Can I power the board from 24V?

Not directly. Use a 24V to 5V DC converter ([discussion 69](https://github.com/nliaudat/esp32_8ch_motor_shield/discussions/69)).

### Can it drive 0-10V or 24V actuators?

No. The drivers are for small DC motors, and 10V destroys them ([discussion 71](https://github.com/nliaudat/esp32_8ch_motor_shield/discussions/71)).

### My motors turn the wrong way

V61 inverts IA/IB. Update to the latest [firmware](https://github.com/nliaudat/floor-heating-controller/releases).
