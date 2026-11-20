# ESP32 pinout and GPIO review

## GPIO mapping status

The current schematic does not contain an ESP32 symbol or assign GPIO numbers. J1 and J2 are generic 1×15 connectors labeled with signal names. Their pin numbers below are connector pad numbers, **not ESP32 GPIO numbers**. The ESP32 DevKit variant and exact header-to-GPIO mapping are TODO; do not infer GPIO numbers from these connector positions.

The GPIO assignments below are the new NFC wiring decisions. They still need to be placed on the schematic and checked against the selected DevKit.

| ESP32 GPIO | Signal/use | Current status and conflict check |
|---:|---|---|
| 21 | I2C SDA: MCP23017 U3, MAX-M10S U4, J6 display header, and planned ST25DV16K | GPIO assignment is from the new plan. The existing sheet has an `I2C_SDA` net but no MCU GPIO mapping. |
| 22 | I2C SCL: MCP23017 U3, MAX-M10S U4, J6 display header, and planned ST25DV16K | GPIO assignment is from the new plan. The existing sheet has an `I2C_SCL` net but no MCU GPIO mapping. |
| 33 | Planned ST25DV GPO, with 10 kΩ pull-up to 3.3 V | GPIO33 is RTC-capable for wake use. Possible conflict: the schematic has `GPS_PPS`, but no GPIO mapping; confirm it is not also assigned to GPIO33. |

## ESP32 header signals in the current schematic

These are the signal labels at the two 15-pin headers. All MCU GPIO assignments remain TODO.

| Connector | Pin | Schematic signal | ESP32 GPIO |
|---|---:|---|---|
| J1 | 1 | Unlabeled | TODO |
| J1 | 2 | GPS_RX | TODO |
| J1 | 3 | GPS_PPS | TODO; check against planned GPIO33 GPO |
| J1 | 4 | VBAT_SENSE | TODO |
| J1 | 5 | GSM_RX | TODO; GSM not in current core hardware list |
| J1 | 6 | GSM_TX | TODO; GSM not in current core hardware list |
| J1 | 7 | GSM_PWR_EN | TODO; GSM not in current core hardware list |
| J1 | 8 | I2S_BCLK | TODO |
| J1 | 9 | NRF_IRQ | TODO |
| J1 | 10 | LORA_DIO0 | TODO |
| J1 | 11 | LORA_RST | TODO |
| J1 | 12 | Unlabeled | TODO |
| J1 | 13 | I2S_WS | TODO |
| J1 | 14 | GND | — |
| J1 | 15 | +5V | — |
| J2 | 1 | SPI_MOSI | TODO |
| J2 | 2 | I2C_SCL | planned GPIO22; physical mapping TODO |
| J2 | 3 | Unlabeled | TODO |
| J2 | 4 | Unlabeled | TODO |
| J2 | 5 | I2C_SDA | planned GPIO21; physical mapping TODO |
| J2 | 6 | SPI_MISO | TODO |
| J2 | 7 | SPI_SCK | TODO |
| J2 | 8 | NRF_CS | TODO |
| J2 | 9 | LORA_CS | TODO |
| J2 | 10 | NRF_CE | TODO |
| J2 | 11 | SD_CS | TODO |
| J2 | 12 | AMP_DIN | TODO; audio is not in the current core hardware list |
| J2 | 13 | MIC_SD | TODO; audio is not in the current core hardware list |
| J2 | 14 | GND | — |
| J2 | 15 | +3.3V | — |

`GPIO1` through `GPIO13` labels elsewhere in the schematic are attached to the MCP23017 expander side; they are not a documented ESP32 GPIO map.

## Boot and input-only pin checks

Assuming a classic ESP32 DevKit V1, review these pins when completing the mapping. The current schematic has no GPIO map, so it is not possible to determine whether any are already assigned or held at unsafe levels during reset.

| GPIOs | Constraint | Review status |
|---|---|---|
| 0, 2, 12, 15 | Strapping pins named in the project requirements. External circuits must not force an unintended boot strap level. | Mapping/levels TODO. |
| 5 | Also listed as a strapping pin in Espressif's classic ESP32 documentation. | Mapping/levels TODO. |
| 34–39 | Input-only; no software-controlled internal pull-up or pull-down. | Mapping TODO; do not assign outputs. |
| 33 | RTC-capable pin for the planned NFC GPO wake signal. | Confirm GPS_PPS does not also use it. |

See Espressif's [ESP32 GPIO and RTC GPIO reference](https://docs.espressif.com/projects/esp-idf/en/v5.3/esp32/api-reference/peripherals/gpio.html) and confirm the selected DevKit exposes the intended pins.
