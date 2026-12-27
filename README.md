# Full-Duplex WiFi Speakerphone with Echo Cancellation

Two Raspberry Pi Pico 2 W speakerphones for hands-free, two-way conversation, with real-time acoustic echo cancellation in C.

[Project report](https://guillaumeahhot.github.io/pico-phone/) · [Demo video](https://www.youtube.com/watch?v=PhDQUoa3IzU)

## Highlights
- 256-tap dual-filter NLMS echo canceller on core 1: 5.76 ms worst case within an 8 ms frame
- 93.7% lower returned-speech power across the wireless link (12 dB)
- PIO I2S microphone capture and DMA-driven DAC playback at 16 kHz
- UDP audio over a Pico-hosted WiFi network, no router needed

## Hardware (per node)
Pico 2 W, INMP441 microphone, MCP4822 DAC, powered speaker, push button

## Layout
- `code/`: firmware (`pico_phone.c`, `aec.c`) and Python analysis tools
- `index.html`, `sections/`, `figures/`: project report

## Build
Open `code/` with the Raspberry Pi Pico VS Code extension (SDK 2.3.1), build, and flash `pico_phone.uf2` to both boards. Connect GPIO 5 to 3.3 V on one board to make it the access point.

Python tools need `numpy`, `pyserial` and `pyqtgraph`.

## Authors
Built for Cornell ECE 4760 by Guillaume Ah-Hot and Aariv Mody. Guillaume led the firmware architecture, multicore integration and WiFi networking.

The DHCP server in `code/dhcpserver/` is third-party (MIT, Damien P. George).
