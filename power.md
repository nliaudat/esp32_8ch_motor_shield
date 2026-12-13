
# Board input (V61) :
* DC only: USB-C, or the 5-12V screw terminal
* 5V is recommended: 12V makes the regulators run hot and has been linked to reboots ([issue 84](https://github.com/nliaudat/esp32_8ch_motor_shield/issues/84))

# Motor supply :
* 3.3V by default
* 5V after a board modification ([discussion 88](https://github.com/nliaudat/esp32_8ch_motor_shield/discussions/88)). The input then feeds the motor drivers directly: use a 5V input only
* never apply 12V to the motors

# Motor drivers :
* V61 : TC118S, 2.4V to 7.2V, up to 1.5A
* older boards : L9110S, 6.5V maximum, about 100mA (180mA peak)

# Old AC versions :
:warning: Boards with an on-board AC (mains) power module are deprecated and unsafe: do not order or build them. Tape is not adequate mains insulation.
