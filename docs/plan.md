# Meteor architecture and plan

**Status:** decisions recorded 2026-11-20. The schematic and PCB still need to be reconciled with this plan; see the TODOs below.

## Purpose

Meteor is an ESP32-based offline radio node for Enclave Messenger: a serverless peer-to-peer messaging system that can exchange messages over local radios and connected phones. The node should retain messages locally and forward them when a peer becomes reachable.

## Hardware and links

| Link or part | Role in Meteor | Implementation/status |
|---|---|---|
| ESP32 DevKit | Main MCU; provides BLE, Wi-Fi SoftAP, and ESP-NOW radios | Planned. The current schematic has J1/J2 headers labeled for ESP32 signals, but no ESP32 component or GPIO-number mapping. Exact DevKit variant is TODO. |
| BLE | Main phone link for pairing and normal phone-to-node communication | Decided. GATT services, authentication, and exact payloads are TODO. |
| NFC, ST25DV16K | Tap-to-pair/bootstrap handoff between a phone and node | V1 uses Adafruit 4701 breakout from The Engineer Store. Add the module and GPO pull-up to the schematic later; they are not there now. |
| ESP32 SoftAP | High-volume phone transfer, such as syncing a backlog | Decided for bulk transfer. This is an ESP32 access point; do not plan on Wi-Fi Direct. Session setup, security, and shutdown behavior are TODO. |
| ESP-NOW | Direct ESP32-to-ESP32 link | Part of the ESP32 radio; no separate hardware. Message routing and coexistence with BLE/SoftAP are TODO. |
| nRF24L01, 2.4 GHz | Additional node radio | U1 is present in the schematic. Its specific traffic role and coexistence with ESP-NOW are TODO. |
| Ra-02, SX1278 LoRa | Additional node-to-node radio for LoRa links | J3/J4 have LoRa-labelled signals, but the Ra-02 module itself is not a schematic/BOM component. Confirm the exact module frequency, antenna, regional rules, and protocol before deployment. |
| microSD | Local store-and-forward message queue | J5 socket is present. Card capacity, endurance, filesystem, and queue format are TODO. |
| RC522 | NFC reader module | Optional and undecided; exclude from the core BOM. A phone cannot tap the RC522 as the node's NFC tag. Decide whether it has a separate reader role or should be dropped. |
| GPS, MAX-M10S | Location/time source | U4 is present in the schematic, but GPS is absent from the current hardware decisions. TODO: retain it, replace it with a breakout, or remove it. |

## Phone pairing and transfer flow

1. **Tap:** the phone reads the ST25DV16K tag over NFC. The tag acts as a bootstrap point; exact NDEF contents and any per-node identifier are TODO.
2. **Pair:** the phone app connects to the node over BLE and completes the pairing/authentication exchange. Credential format, key establishment, and recovery/revocation behavior are TODO.
3. **Bulk transfer:** when a larger sync is needed, the node advertises or starts its ESP32 SoftAP and the app transfers data over IP. Do not use Wi-Fi Direct. SoftAP credentials, encryption, and how the app discovers the node are TODO.
4. **Return to BLE:** after bulk transfer, return to BLE for ordinary phone-to-node communication. Exact lifecycle and timeout policy are TODO.

NFC is for tap-to-pair/bootstrap, BLE is the main phone link, and SoftAP is for bulk transfer. This separation is the current product decision; protocol details remain open.

## ST25DV16K V1 wiring

Use the Adafruit 4701 breakout for V1:

| Breakout pin | Connection |
|---|---|
| VIN/VCC | 3.3 V |
| GND/VSS | GND |
| SDA | ESP32 GPIO21 / shared I2C SDA with MCP23017 and MAX-M10S |
| SCL | ESP32 GPIO22 / shared I2C SCL with MCP23017 and MAX-M10S |
| GPO | ESP32 GPIO33, with a 10 kΩ pull-up to 3.3 V |
| V_EH/VEH | Leave floating; do not use it to power the node |
| AC0/AC1 | The breakout uses its onboard trace antenna; no external antenna coil is needed for V1 |

The GPO is intended to provide an NFC/RF activity signal and can be used as an RTC-capable wake input. GPIO33 may conflict with the schematic's GPS_PPS signal if that signal is assigned to GPIO33; the current schematic does not give a GPIO-number mapping, so confirm this before wiring. The breakout's GPO needs an external pull-up; the 10 kΩ value is the project decision. Its SDA/SCL lines already have 10 kΩ pull-ups, so check total bus pull-up strength after other boards are selected.

The phone's RF field can communicate with the tag without powering the ESP32 node. I2C access from the ESP32 requires the breakout's VCC supply. The tag's harvesting output is not a node power source.

The ST25DV responds at 7-bit I2C addresses 0x2D, 0x53, and 0x57. These do not overlap the MCP23017 range 0x20–0x27 or MAX-M10S default 0x42. J6 is an external display/I2C header with no selected device/address, so the full bus collision check remains open; see [I2C bus](i2c-bus.md).

References: [Adafruit breakout pinout](https://learn.adafruit.com/adafruit-st25dv16k-i2c-rfic-eeprom-breakout/pinouts), [ST25DV16K datasheet](https://www.st.com/resource/en/datasheet/st25dv16k.pdf).

## Power and USB

- The battery plan is one Li-ion cell charged/protected by the TP4056 module. The schematic uses a Battery_Cell symbol with an 18650 holder footprint; exact cell chemistry, capacity, and protection arrangement are TODO.
- The plan names an MT3608 boost module, but it is not a component in the schematic or PCB. The schematic labels +5V at J1 and +3.3V at J2 without showing the converter that generates those rails. MT3608 is a step-up converter; it cannot regulate a cell that is above a 3.3 V target down to 3.3 V. TODO: define the rails and loads, and select/verify a topology for the whole board. Do not treat the current +5V net label as proof that a converter is fitted.
- Keep the phone USB-OTG path data-only (Android USB serial). The phone must not source node power or charge the node. The schematic does not show this USB data path or VBUS isolation. TODO: specify the USB-to-serial path and verify that phone VBUS cannot back-feed the node or TP4056 input. TP4056 charging can exceed the power available from the phone's OTG port.
- ESP32, LoRa, nRF24L01, BLE, SoftAP, SD-card writes, and GPS loads need a measured power budget. In particular, the simultaneous radio-load budget is an open question.

The MT3608 step-up function is described in the [AEROSEMI MT3608 datasheet](https://www.sunrom.com/download/919.pdf).

## Schematic and PCB mismatches

- The schematic has no ESP32 DevKit component or explicit GPIO assignments; J1/J2 are connectors. The exact board and connector mapping must be recorded before relying on the pinout.
- The Ra-02 itself is not present as a component. J3/J4 are generic connectors with male-header footprints despite their socket symbol values.
- The ST25DV16K breakout, GPO pull-up, and USB data-only/OTG path are not present in the schematic.
- A1's schematic footprint field is empty, while the PCB has `Meteor_Modules:TP4056_Protected_Module_USB_C` assigned.
- J12–J15 are in the schematic but absent from the PCB; PCB J9 is present but absent from the schematic.
- MAX-M10S U4 is in the schematic but omitted from the current hardware list. The sheet also retains GSM and audio-related signals/connectors not covered by the current core hardware decisions. TODO: retain or remove each.
- MCP23017 U3, MAX-M10S U4, and display header J6 are on the schematic I2C nets; J6's attached display/address is not specified.

The schematic is newer than the PCB and the exported PDF/ERC report. Treat the schematic as the inspected source; synchronize/export the other files after the design decisions are resolved.

## Open questions

- TODO: RC522 role: keep as a separate optional reader or drop it.
- TODO: V2 bare ST25DV chip with custom coil versus continuing with the V1 breakout.
- TODO: measure the power budget with LoRa, nRF24, and BLE active; include SoftAP, SD writes, GPS, and ESP-NOW concurrency as applicable.
- TODO: choose the exact ESP32 DevKit variant and document every GPIO/header mapping.
- TODO: confirm whether GPIO33 is already assigned to GPS_PPS.
- TODO: define the final battery, voltage rails, and converter topology; reconcile the 3.3 V target with the MT3608 boost module.
- TODO: specify phone pairing payload/security, BLE GATT, SoftAP authentication, and bulk-transfer protocol.
- TODO: confirm the Ra-02 frequency variant, antenna, allowed regional settings, and its traffic role relative to nRF24L01 and ESP-NOW.
- TODO: decide whether GPS, GSM-related signals, and audio/microphone/speaker connectors remain in the product.
- TODO: select the display attached to J6 and include its address in the I2C collision check.
- TODO: verify physical inventory before treating `to buy` as a purchase instruction; the repo does not record stock.
