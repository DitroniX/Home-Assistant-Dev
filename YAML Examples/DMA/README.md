# Getting started with IPEM S3-AI DMA

Interested in exploring raw voltage and current waveforms with Home Assistant and ESPHome? The IPEM S3-AI DMA examples are being developed and tested in the board's [S3 DMA folder](https://github.com/DitroniX/IPEM-S3-AI-ESP32-S3-IoT-Ethernet-Mains-Power-Energy-Monitor/tree/main/Code/DMA).

## Why are the examples in the S3 repository?

DMA is still development work, so we keep it in one self-contained area alongside the board it runs on. The `Code/DMA/WIP/` section brings together the Arduino-framework PlatformIO examples, ESPHome configurations, shared driver, PC capture tools, setup guides and test results.

Keeping these files together makes it easier to develop a change, test it on the hardware and update the instructions at the same time. It also gives you one current set of examples to download, with the matching tools and notes. As we add more examples, they will grow in this same area.

This Home Assistant section is a starting point for finding those resources. It links to the maintained S3 examples so that fixes and improvements stay together as development continues.

## Where to start

1. Read [DMA Basics](https://docs.ditronix.net/projects/ipem-s3-ai/ATM90E36A-DMA-Mode) to understand DMA and prepare the board, including the power-mode jumpers and JP9.
2. Follow [DMA Examples and Testing](https://docs.ditronix.net/projects/ipem-s3-ai/ATM90E36A-DMA-Examples) for firmware commands, measured results and waveform capture. The first hardware tests use the Arduino-framework example with the CT load off.
3. Visit the [Home Assistant / ESPHome overview](https://docs.ditronix.net/projects/home-assistant/DMA-with-IPEM-S3-AI) for the integration approach and links to the [ESPHome development examples](https://github.com/DitroniX/IPEM-S3-AI-ESP32-S3-IoT-Ethernet-Mains-Power-Energy-Monitor/tree/main/Code/DMA/WIP/ESPHome).

The examples are a work in progress. The documented Arduino bench tests have been run on the board; ESPHome hardware validation is the next phase and remains pending.
