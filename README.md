# Meteor

Meteor is an ESP32-based offline radio node for Enclave Messenger. It is planned to store messages locally and exchange them with nearby phones and nodes without depending on a central server.

## Current design

- BLE is the primary phone link. NFC tap-to-pair uses the Adafruit ST25DV16K breakout; ESP32 SoftAP is for bulk transfer.
- ESP-NOW, nRF24L01, and Ra-02 LoRa provide ESP32-to-ESP32 or node-to-node links. Their traffic split is still a TODO.
- A microSD card provides store-and-forward storage. The power plan uses a single-cell Li-ion battery, TP4056 charger/protection module, and MT3608 boost module.
- Phone USB OTG is data-only. The phone must not power the node or charge its battery.

The schematic and PCB have not yet been reconciled with this plan. In particular, the schematic has no explicit ESP32 DevKit component/GPIO mapping, ST25DV breakout, or MT3608 component. See the TODOs and mismatches before ordering or manufacturing.

## Project files

- [Architecture, links, pairing, and open questions](docs/plan.md)
- [ESP32 signal and GPIO map](docs/pinout.md)
- [I2C devices and addresses](docs/i2c-bus.md)
- [Bill of materials](bom.csv)
