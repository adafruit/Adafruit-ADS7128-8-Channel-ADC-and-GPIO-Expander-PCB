## Adafruit ADS7128 8-Channel ADC and GPIO Expander - STEMMA QT / Qwiic PCB

<a href="http://www.adafruit.com/products/6494"><img src="assets/6494.jpg?raw=true" width="500px"><br/>
Click here to purchase one from the Adafruit shop</a>

PCB files for the Adafruit ADS7128 8-Channel ADC and GPIO Expander - STEMMA QT / Qwiic. 

Format is EagleCAD schematic and board layout
* https://www.adafruit.com/product/6494

### Description

The <b>Adafruit ADS7128 8-Channel ADC and GPIO Expander</b> is a bit of a Platypus of the I2C expander world: hard to categorize as just an ADC or a GPIO expander since it combines the capabilities of both with great capabilites! Usually, you only get ADC or I/O so it's nice to see this combo product.

Featuring the aforementioned ADS7128, it can run on 3.3 or 5V logic and power, and all 8 I/O pins can individually configured to perform either 12-bit SAR analog input, push-pull or open drain digital output, or digital input. This makes it great as a general-purpose glue chip when you want to add more pins or analog/open-drain outputs to a microcontroller or microcomputer.

The ADS7128 also has a lot of fancy extras that make it a good ADC companion even if your main core already has analog inputs. It can run in standalone mode with zero-crossing detection or RMS computation. Not only can it count and track threshold crossings, but it also has an alert trigger output. 

Unlike many ADC/expanders, it has two power supplies: the DVDD digital supply and AVDD analog supply are separate so you can use 3V logic for the digital I/O and I2C communications while the analog inputs and digital outputs can be as high as 5V. Or vice versa!

Interfacing is easy - this sensor uses plain, universal I2C. We put this sensor on a breakout board with all the extras needed so you can use it with 3.3V or 5V power/logic microcontrollers. [We have written libraries for Arduino (C/C++) as well as CircuitPython (Python 3)](https://github.com/adafruit/?q=ads7128&type=all&language=&sort=) so you can use this sensor with just about any kind of device, even a Raspberry Pi!

As if that weren't enough, we've also added [SparkFun qwiic](https://www.sparkfun.com/qwiic) compatible [STEMMA QT](https://learn.adafruit.com/introducing-adafruit-stemma-qt) connectors for the I2C bus so you don't even need to solder. Just wire up to your favorite micro with a plug-and-play cable to get analog inputs and digital I/Os ASAP. For a no-solder experience, [just wire up to your favorite micro, like the ESP32 V2  Feather](https://www.adafruit.com/product/5400) using a [STEMMA QT adapter cable](https://www.adafruit.com/?q=stemma%20qt%20cable). The Stemma QT connectors also mean the ADS7128 can be used with our [various associated accessories](https://www.adafruit.com/?q=JST%20SH%204). [QT Cable is not included, but we have a variety in the shop](https://www.adafruit.com/?q=stemma+qt+cable&sort=BestMatch).

### License

Adafruit invests time and resources providing this open source design, please support Adafruit and open-source hardware by purchasing products from [Adafruit](https://www.adafruit.com)!

Designed by Limor Fried/Ladyada for Adafruit Industries.

Creative Commons Attribution/Share-Alike, all text above must be included in any redistribution. 
See license.txt for additional details.
