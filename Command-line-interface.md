The scale as of now is primarily configured via a command line interface over the USB serial connection, the same cable you use to flash the firmware.

The cli can be accessed by opening the monitoring port of your Arduino device while attached to your PC. You can either use the VSCode PlatformIO plugin or the Arduino IDE. Alternatively, you can invoke the monitor program from the shell:

```
# in directory should be blastic-scale

# PlatformIO
pio monitor

# or arduino-cli

arduino-cli monitor --fqbn arduino:renesas_uno:unor4wifi --config baudrate=115200 -p $PORT
```

## Basic commands

- `version`: print the blastic-scale build ID
- `uptime`: uptime according to internal clock
- `debug [level=0]`: set debugging level (verbose logging over serial) to the specified level (default 0). Note that level 2 enables very verbose logging also of the serial layer for wifi data
- `tls::ping [address] [port]`: open a TLS connection to the specified `address:port`, for debugging purposes. See the dedicated page in this wiki for more information.

## Persistence

The whole configuration of the scale is kept in a memory region that can be flushed into EEPROM. The EEPROM is read _only at boot_, and if it passes validation the live configuration is set to the EEPROM values.

- `eeprom::save`: persist the current live configuration to EEPROM
- `eeprom::export`: print the EEPROM in base64 encoding over serial
- `eeprom::defaults`: reset the EEPROM to safe factory defaults
- `eeprom::blank`: blank the EEPROM.

When booting up the dev8ice, you should see via log messages one of these possible EEPROM states:
- EEPROM data is current and valid, values have been loaded into live configuration
- EEPROM data is invalid/blank, live configuration is loaded from safe factory defaults
- EEPROM data is encoded in an older format: boot logic upgraded the format to the current version, but this was not persisted back into EEPROM (allowing for test firmware upgrades and subsequent downgrades). Use the `eeprom::save` command if you are confident of the setup in the new configuration format.

## Scale

- `scale::mode [mode]`: set the mode of the HX711 module: A64, B, A128 (default). Each mode can be calibrated and tared independently, all the following configuration commands operate on the configuration parameters of the currently set mode
- `scale::tare`: set tare to the current sensor reading
- `scale::calibrate [weight]`: calibrate the scale using the current reading for the given known weight
- `scale::configuration`: print the configuration parameters of the current mode
- `scale::raw [median width=1]` perform a measurement and return the raw integer reading from the chip. The optional median width argument determines the number of samples to gather (the median is returned as result)
- `scale::weight [median width=1]`: same as `scale::raw`, but use tare and calibration data to return the actual weight.

## Wifi

- `wifi::status`: print Wifi current status. Use this command to check the version of the wifi bridge flashed on the esp32 chip
- `wifi::timeout [delay]`: view or set (if argument delay is given, in seconds) the timeout for automatic wifi idle disconnection. Factory default is 10 seconds
- `wifi::ssid [ssid]`: view or set the wifi SSID (network name) to connect to
- `wifi::password [password]`: view or set the wifi password
- `wifi::connect`: attempt to connect to the wifi network with the currently configured parameters.

## Plastic weight submission

- `submit::threshold [threshold=0.05]`: view or set the threshold for a valid weight (default is 0.05, intended to be measured in Kilograms)
- `submit::collectionPoint [name]`: view or set the plastic collection point name
- `submit::collectorName [name]`: view or set the plastic collector (person) name
- `submit::urn [urn]`: set the address for the Google Form to send the weight to. The URN is the URL without https:// (http connections are not supported)
- `submit::action [action]`:  send an action, that is button press (OK/NEXT/PREVIOUS/BACK) to the submission process.