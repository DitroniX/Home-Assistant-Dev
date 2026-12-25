# DitroniX Home Assistant and ESPHome

<!-- ditronix-project-overview -->
Connect supported DitroniX boards to Home Assistant using board-specific ESPHome examples for readings, device status and controls.
<!-- /ditronix-project-overview -->

<!-- ditronix-guide-links -->
## Find a guide

[Getting started](https://docs.ditronix.net/projects/home-assistant/Creating-Your-First-Device-in-Home-Assistant---ESPHome) · [YAML examples](https://docs.ditronix.net/code/Home-Assistant-Dev/YAML%20Examples/) · [Components](https://docs.ditronix.net/code/Home-Assistant-Dev/components/) · [Project updates](https://docs.ditronix.net/projects/home-assistant/Updates) · [Discussions](https://github.com/DitroniX/Home-Assistant-Dev/discussions)
<!-- /ditronix-guide-links -->

<!-- ditronix-project-at-a-glance -->
## Project at a glance

| What it offers | Details |
| --- | --- |
| Configurations | Choose the YAML example for your exact board and hardware revision. |
| Components | Use built-in ESPHome components or the external components required by that example. |
| Setup | Review pins, calibration and credentials before validation and installation. |
| Applications | Dashboards, history, notifications and installation-specific automations. |
<!-- /ditronix-project-at-a-glance -->




[Project documentation](https://ditronix.github.io/projects/home-assistant/) · [Home Assistant brochure](https://ditronix.github.io/projects/home-assistant/brochure/) · [ESPHome Device Builder guide](https://esphome.io/guides/getting_started_hassio/)

## Current integrations

| Board or component | What is available | Start here |
| --- | --- | --- |
| WREN C5 | Dual motor control for compatible recliners and actuators, plus fault, voltage and temperature monitoring. The example drives the TCA6408A expander from the YAML. | [Setup notes](YAML%20Examples/WREN%20C5/) · [WREN YAML](YAML%20Examples/WREN%20C5/wren-c5-esphome.yaml) · [WREN documentation](https://ditronix.github.io/WREN-Recliner-Linear-Motor-Controller-IoT-Home-Automation/Home-Assistant-and-ESPHome.html) |
| IPEM SIX | The documented single-phase example monitors up to six current channels across two banks. See the example notes for power, energy, thresholds and diagnostics. | [Setup notes](YAML%20Examples/IPEM%20SIX/) · [Version 1.02.10 YAML](YAML%20Examples/IPEM%20SIX/ipem-six-c5-v1.02.10.yaml) · [IPEM SIX documentation](https://ditronix.github.io/projects/ipem-six/) |
| EPEM ATM90E36 | Example configuration using the DitroniX external metering component. Match the configuration to the board revision. | [EPEM YAML](YAML%20Examples/EPEM%20ATM90E36/epem-atm90e36.yaml) · [ATM90E36 component](components/ATM90E36/) |
| IBEM C3 | Development examples for battery energy and inverter current monitoring. Check the relevant calibration notes before use. | [IBEM C3 examples](YAML%20Examples/IBEM%20C3/) |
| TCA6408A | Development component and standalone input/output examples. | [Component](components/tca6408/) · [Example YAML](YAML%20Examples/TCA6408A/) |

## Add a board

1. Pick the YAML for your exact board and read its setup notes. Review the pins, sensor settings and calibration before installing it.
2. Open the configuration in ESPHome Device Builder and add your own Wi-Fi, API encryption and OTA credentials as required. Keep credentials out of committed YAML.
3. Validate the configuration and install it over USB for the first setup. Use OTA for later updates where the installed example enables it.
4. Add the device through the ESPHome integration in Home Assistant. Check its entities and test the controls or readings on the hardware before creating automations.

Use the board's installation guidance for power, wiring and operating limits. Keep independent safety controls for equipment where unintended movement or failure could cause harm.

## DMA with IPEM S3-AI

[DMA overview and ESPHome context](https://docs.ditronix.net/projects/home-assistant/DMA-with-IPEM-S3-AI) · [Code-directory reference](YAML%20Examples/DMA/) · [Canonical S3 DMA firmware](https://github.com/DitroniX/IPEM-S3-AI-ESP32-S3-IoT-Ethernet-Mains-Power-Energy-Monitor/tree/main/Code/DMA)

All DMA firmware remains in the S3 repository, including the ESPHome variants. This repository cross-references it; ESPHome physical validation is pending.

## Development and support

These are board-specific examples. Review the release notes and validate on your hardware before relying on them. Contributions and questions are welcome in [Discussions](https://github.com/DitroniX/Home-Assistant-Dev/discussions). Report reproducible problems in [Issues](https://github.com/DitroniX/Home-Assistant-Dev/issues).

[DitroniX Shop](https://ditronix.net/) · [Contact DitroniX](https://ditronix.net/pages/contact)

[Hackster](https://www.hackster.io/DitroniX) · [X / Twitter](https://twitter.com/DitroniX) · [LinkedIn](https://www.linkedin.com/in/g8puo/) · [Support the STEM projects](https://www.buymeacoffee.com/DitroniX)

**Dave Williams · Maidstone, UK**

Electronics engineer, software developer, R&D support, RF engineering, product certification and testing, and STEM ambassador.

## STEM

**Supporting [STEM Learning](https://www.stem.org.uk/)**

Life is one long exciting learning curve, help others by setting the seed to knowledge.

<p align="center"><a href="https://www.stem.org.uk/"><img src="https://raw.githubusercontent.com/DitroniX/DitroniX/main/Files/STEM%20Learning.png" alt="DitroniX supporting STEM Learning" width="49%"></a> <img src="https://raw.githubusercontent.com/DitroniX/DitroniX/main/Files/STEM%20Ambassadors%20Volunteer.png" alt="STEM Ambassadors Volunteer" width="49%"></p>

## Reference documents

- [WREN C5 — Board devices and functions](https://github.com/DitroniX/WREN-Recliner-Linear-Motor-Controller-IoT-Home-Automation/wiki/Board-Devices-and-Functions)
- [IPEM S3-AI — Board devices and functions](https://github.com/DitroniX/IPEM-S3-AI-ESP32-S3-IoT-Ethernet-Mains-Power-Energy-Monitor/wiki/Board-Devices-and-Functions)
- [EPEM — Board devices and functions](https://github.com/DitroniX/EPEM-Ethernet-Power-Energy-Monitor/wiki/Board-Devices-and-Functions)
- [ESPRanger — Board devices and functions](https://github.com/DitroniX/ESPRanger-LoRa-GNSS-GPS-IMU-RS485-60V/wiki/Board-Devices-and-Functions)
- [ESPKnack — Board devices and functions](https://github.com/DitroniX/ESPKnack-LoRa-Isolated-I-Os-RS485-5-60V-4-20mA-Relays-DIN/wiki/Board-Devices-and-Functions)
- [ESPuno Pi Zero — Board devices and functions](https://github.com/DitroniX/ESPuno-Pi-Zero_WiFi-BT-Zigbee-Thread-60V/wiki/Board-Devices-and-Functions)
