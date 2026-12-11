# DitroniX Home Assistant and ESPHome

Connect supported DitroniX boards to Home Assistant using the ESPHome examples in this repository. Use a dashboard to see readings and device status, then add history, notifications or automations that suit your installation.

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

## Development and support

These are board-specific examples. Review the release notes and validate on your hardware before relying on them. Contributions and questions are welcome in [Discussions](https://github.com/DitroniX/Home-Assistant-Dev/discussions). Report reproducible problems in [Issues](https://github.com/DitroniX/Home-Assistant-Dev/issues).

Dave Williams · DitroniX · Maidstone, UK

## DitroniX shops

<p align="center"><a href="https://ditronix.net/"><img src="https://raw.githubusercontent.com/DitroniX/DitroniX/main/Files/DitroniX%20Shop.png" alt="DitroniX Shop" width="49%"></a> <a href="https://www.ebay.co.uk/usr/ditronixuk"><img src="https://raw.githubusercontent.com/DitroniX/DitroniX/main/Files/eBay%20Shop.png" alt="DitroniX eBay Store" width="49%"></a></p>
