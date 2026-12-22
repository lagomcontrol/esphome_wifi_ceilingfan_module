# WiFi ceiling fan ESPHome module

> [!WARNING]
> Lagom Control is not affiliated with, endorsed by, or approved by Ventair or SkyFan, and this module is not intended to provide OEM functionality. Use of this module will void any warranties you may have with them.
>
> The official Ventair app needs the factory module. This module is for Home Assistant only.

This is the ESPHome firmware for our ceiling fan module, a small ESP32 board that goes where the SKYAPPCM or FLINKPIX module sits in compatible Ventair SkyFan DC fans. Home Assistant then runs the fan and light over your own network.

If you'd rather not build one, you can buy it ready to plug in:
https://lagomcontrol.com.au/product/wifi-ceiling-fan/

## Features
- Fan: on and off, 6 speeds, forward and reverse
- Light: on and off, brightness (5 steps), colour temperature (3000K, 4000K, 5000K)
- Changes made with the fan's remote show up in Home Assistant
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
1. Turn the fan's power off at the switchboard. Unplug the factory module from the fan controller, plug this one in and turn the power back on.
2. Join the `Ceiling Fan ESP` WiFi hotspot from your phone. The setup page opens: pick your WiFi network and enter its password.
3. Home Assistant discovers the module as `ceilingfan-xxxxxx`, where the end of the name comes from the module's MAC address. Click Configure.
4. If your fan has a light, enable the Light entity in Home Assistant. It's hidden by default because some models don't have one.
5. Set Fan Model to your fan's size. The power estimate uses it.

## Flashing
Download the factory image from [Releases](../../releases) and flash it at offset `0x0` with [ESPHome Web](https://web.esphome.io) or esptool:

```bash
esptool --chip esp32c3 -p /dev/ttyACM0 -b 921600 write-flash 0x0 ceilingfan_wifi_factory_1.2.1.bin
```

To build it yourself, add `ceiling_fan.yaml` to your ESPHome dashboard, uncomment the `!secret` lines for the API key and WiFi, and compile. The config validates on ESPHome 2026.11.1.

## Technical details
I wanted everything on Home Assistant's normal fan and light controls, without extra dropdowns or external libraries. The fan's MCU uses its own numbers for speed, brightness and colour, so lambdas catch each call and convert it.

### Fan speed (datapoint 3)
MCU values 1 to 6 are speeds 1 to 6, which Home Assistant shows as 16.6%, 33.3%, 50%, 66.6%, 83.3% and 100%.

Before v1.1.0 this firmware treated value 6 as the 33% step, the same as the projects it was based on. On these fans 6 is full speed, so asking for 33% ran the fan flat out.

### Brightness (datapoint 16)
MCU values 1 to 5 are 20%, 40%, 60%, 80% and 100%.

### Colour temperature (datapoint 19)
0 is 5000K, 1 is 4000K and 2 is 3000K.

### WiFi transmit power
The radio runs at 8.5 dB. ESPHome's default is 20 dB, but some batches of C3 Super Mini boards have a poorly matched antenna, and at full power their hotspot never shows up even though the firmware is running. 8.5 dB is plenty from inside a fan canopy. If your board has a good antenna and you need more range, raise `output_power`.

### Settings after a power cut
ESPHome saves states about every 60 seconds. If you change something less than a minute before the power goes off, it may not come back.

## License

Released under the GNU General Public License v3.0, see [LICENSE](LICENSE). The firmware builds on ESPHome, whose C++ runtime is also GPLv3.

## Credits

The datapoints, the pinouts and the original idea came from:
- https://github.com/jeggleston1981/skyfandc

Other people have built similar things:
- https://github.com/Jagomeister/ESPHome-SkyFan-DC
- https://github.com/SirMrDexter/skyfandc
- https://github.com/timothyarnold1982/VentairSkyfanDC
- https://github.com/husnainali09/skyfandc
