# I2C bus

## Bus wiring

The new design decision assigns ESP32 GPIO21 to SDA and GPIO22 to SCL at 3.3 V. The current schematic has `I2C_SDA` and `I2C_SCL` signal nets on J2, but does not identify an ESP32 component or map those signals to GPIO numbers.

## Devices and addresses

| Device / reference | Address (7-bit) | Status on current schematic | Notes |
|---|---|---|---|
| MCP23017, U3 | 0x20–0x27 | Present | Address is selected by A2:A0. Record the actual strap value after confirming the schematic/PCB connections. Microchip requires the hardware address pins to be biased. |
| MAX-M10S, U4 | 0x42 default | Present | The u-blox data sheet lists 0x42 as the default I2C address; it can be reconfigured. The schematic also exposes UART signals. |
| ST25DV16K, Adafruit 4701 | 0x2D, 0x53, 0x57 | Planned; absent from schematic | One tag responds at these three addresses. The breakout is powered from 3.3 V for host I2C access. |
| External display at J6 | TODO | Connector present; display/device absent | J6 carries I2C_SDA and I2C_SCL. The display model and address have not been selected, so the complete bus collision check is not closed. |

The known addresses do not collide: the ST25DV addresses are outside the MCP23017's 0x20–0x27 range and differ from the MAX-M10S default 0x42. This check is conditional on the MCP23017 straps and MAX-M10S address remaining as stated, and does not include an unknown device at J6.

## ST25DV16K V1 wiring

| Signal | Connection |
|---|---|
| VIN/VCC | 3.3 V |
| GND/VSS | GND |
| SDA | GPIO21 / shared SDA |
| SCL | GPIO22 / shared SCL |
| GPO | GPIO33, external 10 kΩ pull-up to 3.3 V |
| V_EH/VEH | Floating |
| AC0/AC1 | Use the breakout's onboard trace antenna; no external coil connection for V1 |

Adafruit's breakout has 10 kΩ pull-ups on SDA/SCL. Its GPO needs an external pull-up greater than 4.7 kΩ; the project's selected value is 10 kΩ. Check the combined bus pull-up resistance after connecting all modules. The RF tag side can be energized by a phone field; ESP32 I2C access requires the board's VCC supply.

## References

- [Microchip MCP23017 datasheet](https://ww1.microchip.com/downloads/en/DeviceDoc/20001952C.pdf)
- [u-blox MAX-M10S datasheet](https://content.u-blox.com/sites/default/files/MAX-M10S_DataSheet_UBX-20035208.pdf)
- [ST25DV16K datasheet](https://www.st.com/resource/en/datasheet/st25dv16k.pdf)
- [Adafruit ST25DV16K breakout pinout](https://learn.adafruit.com/adafruit-st25dv16k-i2c-rfic-eeprom-breakout/pinouts)
