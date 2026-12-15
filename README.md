# WiFi ceiling fan ESPHome module

> [!WARNING]
> Lagom Control is not affiliated with, endorsed by, or approved by Ventair or SkyFan, and this module is not intended to provide OEM functionality. Use of this module will void any warranties you may have with them.
>
> The official Ventair app needs the factory module. This module is for Home Assistant only.

ESPHome firmware for a WiFi module that plugs into compatible Ventair SkyFan DC ceiling fans in place of the factory module (SKYAPPCM). It swaps the cloud-dependent module for an ESP32 running ESPHome, so Home Assistant controls the fan and light over your local network.

Fan speed, brightness and colour temperature work with Home Assistant's standard fan and light controls.

Buy the module ready to plug in:
https://lagomcontrol.com.au/product/wifi-ceiling-fan/

## Features
- Fan: on and off, 6 speeds, forward and reverse
- Light: on and off, brightness (5 steps), colour temperature (3000K, 4000K, 5000K)
- Two-way sync: changes made with the fan's remote show up in Home Assistant
- Power-on state for the fan and the light: restore, always on or always off
- Estimated fan and light power use, based on the fan model you pick
- Mode (normal, eco, sleep) and timer from the fan's controller, hidden by default
- WiFi signal sensor

## Compatible fans
The 900, 1200, 1300, 1400 and 1500 mm DC models that use the SKYAPPCM or FLINKPIX module. The full model list is on the [product page](https://lagomcontrol.com.au/product/wifi-ceiling-fan/).

## Hardware
- ESP32-C3 Super Mini (esp32-c3-devkitm-1)
- Custom adaptor PCB with a USB-A plug that fits the fan's module socket
- Tuya MCU on UART, TX GPIO20 and RX GPIO21 at 9600 baud
- Status LED on GPIO8

## Setup
1. Unplug the factory module from the fan controller and plug in this one.
2. Join the `Ceiling Fan ESP` WiFi hotspot from your phone. The setup page opens: pick your WiFi network and enter its password.
3. Home Assistant discovers the module as `ceilingfan-xxxxxx`, where the end of the name comes from the module's MAC address. Click Configure.
4. If your fan has a light, enable the Light entity in Home Assistant. It's hidden by default because some models have no light.
5. Set Fan Model to your fan's size, so the power estimate uses the right figures.

## Flashing
Download the factory image from [Releases](../../releases) and flash it at offset `0x0` with [ESPHome Web](https://web.esphome.io) or esptool:

```bash
esptool --chip esp32c3 -p /dev/ttyACM0 -b 921600 write-flash 0x0 ceilingfan_wifi_factory_1.2.1.bin
```

To build it yourself, add `ceiling_fan.yaml` to your ESPHome dashboard, uncomment the `!secret` lines for the API key and WiFi, and compile. The config validates on ESPHome 2026.11.1.

## Technical details
I wanted all controls to map to Home Assistant's native fan and light controls, without secondary dropdowns or external libraries. Because of how the datapoints work on this MCU, lambdas intercept every call and map Home Assistant's values to the MCU's values.

- ### Colour temperature (datapoint 19)
  - 0 -> 5000K
  - 1 -> 4000K
  - 2 -> 3000K
- ### Brightness (datapoint 16)
  - 1 -> 20%
  - 2 -> 40%
  - 3 -> 60%
  - 4 -> 80%
  - 5 -> 100%
- ### Fan speed (datapoint 3)
  - 1 -> 16.6%
  - 2 -> 33.3%
  - 3 -> 50.0%
  - 4 -> 66.6%
  - 5 -> 83.3%
  - 6 -> 100%
  - Earlier firmware, and the projects it was based on, treated MCU value 6 as the 33% step. On these fans that runs the fan at full speed, so from v1.1.0 the speeds map straight through.
- ### WiFi transmit power
  - The radio runs at 8.5 dB instead of ESPHome's default 20 dB. Some batches of C3 Super Mini boards have a poorly matched antenna, and at full power their hotspot never shows up even though the firmware is running. 8.5 dB is plenty from inside a fan canopy. If you build it yourself for a board with a good antenna and need more range, raise `output_power`.
- ### Restoring settings after a power cut
  - ESPHome saves entity states about every 60 seconds, so a change made less than a minute before the power goes off may not restore.

## License

Released under the GNU General Public License v3.0, see [LICENSE](LICENSE). The firmware builds on ESPHome, whose C++ runtime is also GPLv3.

## Credits

Datapoints, module pinouts and the original idea come from:
- https://github.com/jeggleston1981/skyfandc

Similar projects:
- https://github.com/Jagomeister/ESPHome-SkyFan-DC
- https://github.com/SirMrDexter/skyfandc
- https://github.com/timothyarnold1982/VentairSkyfanDC
- https://github.com/husnainali09/skyfandc
