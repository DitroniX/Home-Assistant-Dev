# IPEM SIX | ESP32C5 | DUAL ATM90E32 IoT Mains Power Energy Monitor

**ESPHome setup** · Choose the YAML for your board and example. The YAML sets the board to `esp32-c5-devkitc-1`. Fill in any required `!secret` values in your local `secrets.yaml`. Validate the YAML in ESPHome Device Builder before installing it.

[Home Assistant guide](https://ditronix.github.io/projects/home-assistant/) · [Home Assistant brochure](https://ditronix.github.io/projects/home-assistant/brochure/)

## **IPEM SIX - ESPHome Example Code**

This is a fully working ESPHome YAML development code for IPEM SIX, for Home Assistant.

[![IPEM SIX Preview](https://github.com/DitroniX/IPEM-SIX-ESP32C5-ATM90E32-IoT-Mains-Power-Energy-Monitor/blob/main/Datasheets%20and%20Information/IPEM%20SIX%20-%20Overview.png?raw=true)](https://github.com/DitroniX/IPEM-SIX-ESP32C5-ATM90E32-IoT-Mains-Power-Energy-Monitor)

## Summary

**IPEM SIX** C5 provides a complete energy monitoring platform:

✅ 6 Current channels for either CT Clamps or Rogowski Coil  
✅ Dual ATM90E32 polyphase metering  
✅ Import/export detection  
✅ Per-channel energy tracking  
✅ Per-bank energy tracking  
✅ Home Assistant native integration (ESPHome)  
✅ WiFi diagnostics   
✅ Health monitoring  
✅ Configurable load alerts  
✅ OTA updates  
✅ ESP32-C5 performance platform 2.4GHz and 5GHz bands 


Designed as a professional-grade residential and small commercial energy monitoring solution.

## Snippet of the ESPHome Dash

![IPEM SIX ESPHome Preview](https://github.com/DitroniX/Home-Assistant-Dev/blob/main/YAML%20Examples/IPEM%20SIX/ipem-six-c5-single-phase-six-channel.png)

## Timeline

Now the code has been released and tested as a single phase with up to six inputs, other features and variants will also be provided.

IPEM SIX ESPHome functionality Wish List:

✅ TMP102 Board Ambient Temperature  
✅ Labelling Current Inputs using substitutions  
✅ ADC Integration  
✅ Prepare for Integrated Options phase  
✅ Code housekeeping  
* RS485 MODBUS
* GPIO Control (GPI/PWM)
* OPTO Isolator Output Control
* OLED Support (Display Panel)

Integrated Options Development:

✅ Single Phase
* Split Phase
* Two Phase, over the Two Banks
* Three Phase

## **Code Overview**

**IPEM SIX C5** is a professional 6-channel dual-bank energy monitoring device based on the **ESP32-C5** platform and dual **ATM90E32** energy measurement ICs.

Demonstrate the power of the IPEM SIX by reading the all the data from the six current clamps and  input voltages, and provide a large range of information.

Provide:

-   Live sensor updates
-   Configuration control
-   Device status
-   Diagnostics

The device code presents:

-   6 independent CT current channels
-   Dual-bank monitoring architecture
-   Real-time power monitoring
-   Import/export power calculation
-   Energy accumulation (kWh)
-   Voltage and frequency measurement
-   Power factor and reactive power monitoring
-   Internal temperature monitoring
-   Wi-Fi diagnostics
-   Health/Status monitoring
-   Configurable load activity thresholds
-   LED heartbeat indication

Designed for integration with **Home Assistant via ESPHome API**.

## Documentation - IPEM SIX Firmware Overview

### **Basic Examples**

During development, I took baby steps in understanding how YAML worked and how to integrate the various elements of the IPEM SIX board.   These examples have been included for your information, in the Basic Examples folder.

### **Status**

The code should work as it is but you will ideally need to update the ESPHome API details, which I have xxxx out.

### Enable Home Assistant API
	api:
	  encryption:
	    key: "xxxx="

	ota:
	  - platform: esphome
	    password: "xxxx"

	wifi:
	  ssid: !secret wifi_ssid
	  password: !secret wifi_password

	  # Enable fallback hotspot (captive portal) in case wifi connection fails
	  ap:
	    ssid: "Wren-C5-Test Fallback Hotspot"
	    password: "xxxx"

## **Full Code Example View**

The initial release of this code is for single phase and six channels.  The code will be updated for split and three phase.

This is an example of the ESPHome Dash view


## **Open Source**
 
  This test code is OPEN SOURCE and formatted for easier viewing.  Although is is not intended for real world use, it may be freely used, or modified as needed.
  
  It is distributed on an "AS IS" BASIS, WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.

[Project README](https://github.com/DitroniX/Home-Assistant-Dev#readme)

## Further information

| Project resources | Community and support |
| --- | --- |
| [Code examples](https://ditronix.github.io/code/Home-Assistant-Dev/components/) for firmware and sketches | [Discussions](https://github.com/DitroniX/Home-Assistant-Dev/discussions) for questions and feedback |
| [Datasheets and information](https://github.com/DitroniX/Home-Assistant-Dev/tree/main/Datasheets%20and%20Information) for hardware documentation | [Issues](https://github.com/DitroniX/Home-Assistant-Dev/issues) for bug reports and fixes |
| [Files and Code Folders](https://ditronix.github.io/repositories.html) for the repository directory | [Contact DitroniX](https://ditronix.net/pages/contact) |
| [Project documentation](https://ditronix.github.io/projects/home-assistant/) · [Product brochure](https://ditronix.github.io/projects/home-assistant/brochure/) | [Other DitroniX projects](https://github.com/DitroniX?tab=repositories) |

[Hackster](https://www.hackster.io/DitroniX) · [X / Twitter](https://twitter.com/DitroniX) · [LinkedIn](https://www.linkedin.com/in/g8puo/) · [Support the STEM projects](https://www.buymeacoffee.com/DitroniX)

**Dave Williams · Maidstone, UK**

Electronics engineer, software developer, R&D support, RF engineering, product certification and testing, and STEM ambassador.

## STEM

**Supporting [STEM Learning](https://www.stem.org.uk/)**

Life is one long exciting learning curve, help others by setting the seed to knowledge.

<p align="center"><a href="https://www.stem.org.uk/"><img src="https://raw.githubusercontent.com/DitroniX/DitroniX/main/Files/STEM%20Learning.png" alt="DitroniX supporting STEM Learning" width="49%"></a> <img src="https://raw.githubusercontent.com/DitroniX/DitroniX/main/Files/STEM%20Ambassadors%20Volunteer.png" alt="STEM Ambassadors Volunteer" width="49%"></p>

<!-- ditronix-image-thumbnails -->
## Image previews

Select a thumbnail or filename to view the original image.

| Preview | Preview | Preview |
| --- | --- | --- |
| [<img src="ipem-six-c5-single-phase-six-channel.png" alt="ipem-six-c5-single-phase-six-channel" width="180" loading="lazy">](ipem-six-c5-single-phase-six-channel.png)<br>[ipem-six-c5-single-phase-six-channel.png](ipem-six-c5-single-phase-six-channel.png) |  |  |
<!-- /ditronix-image-thumbnails -->
