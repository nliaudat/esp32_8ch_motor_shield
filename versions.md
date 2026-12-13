# Board versions

**Order V61.** Check your board version before choosing motors or a power supply.

| Version | Motor driver | Motor voltage | Board power | Motor connectors | Status |
|---|---|---|---|---|---|
| V61 (rev 4.51) | TC118S | 3.3V by default, 5V after modification | USB-C or 5-12V DC (5V recommended) | Screw terminals | Current, [release files](https://github.com/nliaudat/esp32_8ch_motor_shield/releases/tag/v61) |
| v59 beta | prototype | see the [changelog](./changelog.md) | DC | Screw terminals | Beta, no release files |
| v58 (rev 1.49 to 1.52) | L9110S | 6.5V maximum | :warning: AC mains module | Screw terminals | Deprecated, unsafe |
| v57 and earlier | L9110S | 6.5V maximum | :warning: AC mains module on most variants | RJ11 up to v57 | Deprecated, unsafe |

## Cases

* V61 : community case in [box/v60](./box/v60)
* v57 (RJ11) : [box/box-V57rev-1.48](./box/box-V57rev-1.48)

## Firmware

* V61 inverts IA/IB motor control: use the latest [floor-heating-controller](https://github.com/nliaudat/floor-heating-controller/releases)
* In `config.yaml`, `bemf_trigger_initial_value` is `0.650` for V61 and `0.105` for boards older than v60
