# Blastic scale

blastic-scale is a [Precious Plastic](https://www.preciousplastic.com/) project for providing an IoT scale to keep track of the amount of recycled plastic.

This repository contains the firmware for the [UNO R4 WiFi](https://docs.arduino.cc/hardware/uno-r4-wifi/) board that powers the scale.

The scale has a display that shows the current weight. Using the capacitive buttons on the board, the user can measure the weight, then select the plastic type, and finally initiate the upload of the measurement to a Google Form provided by Precious Plastic.

## Flashing the release

If you do not want to setup a development environment (VScode + PlatformIO plugin), you should:
- install the [arduino-cli](https://arduino.github.io/arduino-cli/1.1/installation/) command line
- download the .bin file from the the latest release
- attach the board to the USB port, then list the available connections and take note of your `$PORT`:
```bash
arduino-cli board list --fqbn arduino:renesas_uno:unor4wifi
```
- upload the firmware:
```bash
arduino-cli upload --fqbn arduino:renesas_uno:unor4wifi -i /path/to/blastic-scale-*.bin -p $PORT
```
