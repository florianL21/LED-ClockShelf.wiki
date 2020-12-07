Wiring of the ESP32 is higly customizable.
This can be changed and tweaked very easily by modifying the [Configuration.h](https://github.com/florianL21/LED-ClockShelf/blob/master/include/Configuration.h) file.

The following table are the default values that the code comes preconfigured with:

| Connection              | Pin | Location in config | Comment   |
|-------------------------|-----|--------------------|-----------|
| LED strip data          | 21  | [LED_DATA_PIN](https://github.com/florianL21/LED-ClockShelf/blob/9666e70f3a2a37530fd1bfcb5b477c4d2043c299/include/Configuration.h#L132) | (MANDATORY) This is the pin to which the LED strip is connected to. |
| Internal LED strip data | 22  | [DOWNLIGHT_LED_DATA_PIN](https://github.com/florianL21/LED-ClockShelf/blob/9666e70f3a2a37530fd1bfcb5b477c4d2043c299/include/Configuration.h#L165) | (OPTIONAL) This is the pin to which the LED strip of the internal dowlighter LED's is connected to in case they are separated. This only takes effect if [APPEND_DOWN_LIGHTERS](https://github.com/florianL21/LED-ClockShelf/blob/9666e70f3a2a37530fd1bfcb5b477c4d2043c299/include/Configuration.h#L147) Is set to `false`. |
| Light sensor            | 34  | [LIGHT_SENSOR_PIN](https://github.com/florianL21/LED-ClockShelf/blob/9666e70f3a2a37530fd1bfcb5b477c4d2043c299/include/Configuration.h#L225) | (OPTIONAL) This is the pin to which the light sensor is connected in case it is enabled by setting [ENABLE_LIGHT_SENSOR](https://github.com/florianL21/LED-ClockShelf/blob/9666e70f3a2a37530fd1bfcb5b477c4d2043c299/include/Configuration.h#L219) to `true`.

## Default wiring:
This is the minimal wiring diagram according to the default configuration:
![](https://github.com/florianL21/LED-ClockShelf/blob/master/doc/images/Wiring.png)

The WS2812B LED Strips should be wired together by connecting the pads like shown on the diagram above. The Connections of the LED strips in the default config is done like this:
![](https://github.com/florianL21/LED-ClockShelf/blob/master/doc/images/ConnectionDiagramm.png)

## Power Supply specs
The +5V and GND connections of the LED strip should be connected straight to a suitable 5V power supply.<br>
The ESP32 can also be connected straight to the power supply, just make sure to connect the +5V to the VIN pin and NOT the 3V pin!!<br>
The required wattage/Max current rating needed can be easily calculated:<br>
According to the manufacturer of the WS2813B LED's each LED consumes a maximum of 0.24W per piece. (figure taken form [here](http://www.world-semi.com/Certifications/details-114-5_117.html)).<br><br>
This means for the default configuration (32 Segments with 12 LED's each and an additional 12 downlighter LED's The power supply should at least be able to handle (32 * 12 + 12)*0.24 = 95W which is around 20A at 5V to have a little bit of headroom.
