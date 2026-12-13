# First start (V61)

This page covers the floor heating use with [floor-heating-controller](https://github.com/nliaudat/floor-heating-controller). Its README and [wiki](https://github.com/nliaudat/floor-heating-controller/wiki) are the reference if they differ from this page.

## 1. Before powering

Check your [power supply and motor voltage](./power.md).

## 2. Configure

Choose one of the two ways:

* **ESPHome on your computer** : clone the firmware repository, copy `secrets.yaml.example` to `secrets.yaml` and fill it in.
* **ESPHome Builder (Home Assistant add-on)** : start from [esphomebuilder.yaml](https://github.com/nliaudat/floor-heating-controller/blob/main/esphomebuilder.yaml). To use your own sensors or channel settings, you have to fork the firmware repository and point `url` to your fork.

In your configuration, check:

* the board package in `config.yaml` : `board_esp32.yaml` or `board_esp32-C3.yaml`
* your room temperature sensors in `sensor_temperature.yaml`, and the `temperature_sensor` of each channel in `config.yaml`
* `bemf_trigger_initial_value` : `0.650` for V61

## 3. First flash

* Detach the ESP32 board from the shield and connect it by USB
* Press the boot button for 2-3 seconds before the serial connection initializes
* Run `esphome run config.yaml` (or install from ESPHome Builder)
* Unplug the USB cable, put the ESP32 back on the shield while everything is unpowered, then power the shield (see [power](./power.md))

Later updates go over Wi-Fi. After an OTA update, press the EN (reset) button to run the new firmware.

## 4. OneWire sensors (optional)

The two DS18B20 sensors measure the input and output temperature of the heating circuit. For wiring and the pull-up resistor, see the [1-wire page](https://github.com/nliaudat/esp32_8ch_motor_shield/wiki/1%E2%80%90wire-temperature-sensors).

Use the "Test onewire bus" button: the sensor addresses appear in the logs. Copy them into `dallasaddress_input` and `dallasaddress_output` in `config.yaml`, then install again.

## 5. Valve calibration

About one minute after boot, the firmware runs a valve maintenance: channels 1, 3, 5 and 7 open and close several times, then channels 2, 4, 6 and 8.

The end of travel is detected from the motor's [BEMF](https://github.com/nliaudat/floor-heating-controller/wiki/Bemf-explanation). The logs show the voltage at which each endstop was reached. If a motor stops too early, or does not stop at the end, adjust `bemf_trigger_N` for that channel (see the [trigger calculation](https://github.com/nliaudat/floor-heating-controller/wiki/BEMF-trigger-calculation)).

## 6. Next

* [Heating modes](https://github.com/nliaudat/floor-heating-controller/wiki)
* [Thermal performance indicators](https://github.com/nliaudat/floor-heating-controller/blob/main/docs/thermal_performance_indicators.md)
