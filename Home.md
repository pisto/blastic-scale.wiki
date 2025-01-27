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

Please do remember that you may need to update the [USB bridge firmware](https://github.com/arduino/uno-r4-wifi-usb-bridge/) of your board, with [this](https://support.arduino.cc/hc/en-us/articles/16379769332892-Restore-the-USB-connectivity-firmware-on-UNO-R4-WiFi-with-espflash) suggested procedure.

# First boot of the scale

Once you have assembled and flashed the scale, you should set some necessary configuration parameters on the device. All the configuration is currently handled via the [command line interface](https://github.com/pisto/blastic-scale/wiki/Command-line-interface). In order, you should:

- plug the USB cable to the scale and your laptop
- start the serial monitor (see [instructions](https://github.com/pisto/blastic-scale/wiki/Command-line-interface))
- reset the device via the hardware reset button: you should observe the boot log on the serial monitor
- configure your device:
  - scale: first set the mode (`scale::mode`), then tare (`scale::tare`), then place a known weight on the scale, and calibrate it (`scale::calibrate [known weight]`)
  - set the wifi parameters (`wifi::ssid` and `wifi::password`) and test the connection (`wifi::connect`)
  - set the collection point name (`submit::collectionPoint`)
- save the configuration (`eeprom::save`).

Once you have walked through the above list, it is safe to unplug or otherwise power down the scale. The battery may also be used now as a power source, without risk of loding your configuration.