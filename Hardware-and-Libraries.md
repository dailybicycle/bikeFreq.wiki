The spirit of DIY was integral to the development of this project and as such the materials employed, both physical and digital, were sourced from diverse spectrum of origins.

  

### Antennas
The stock antennas shipped with the Dragino LoRa shields yielded poor consistency of connection and were upgraded to two models of omnidirectional external antennas:
*    [Linx HDP Series Antenna](https://www.mouser.com/datasheet/2/238/ant-8_9-hdp-ccc-1316698.pdf)
*    [Linx OC Series Antenna](https://www.mouser.com/datasheet/2/238/ant-916-oc-lg-ccc-1659418.pdf)

<img src="images/Aftermarket_antennas.jpeg" width="600"/>

These antennas were ordered and shipped from [Mouser](https://www.mouser.com) from their warehouse in [Mansfield, TX](https://goo.gl/maps/FEZLRYhVjkHyk1b36).

### Proximity indication
The RSSI indication system uses [Adafruit Flora Neopixels](https://www.adafruit.com/product/1260) which allow a spectrum of proximity indication.

<img src="images/Adafruit_neopixel.jpg" width="300"/>

These programmable LEDS were were left over from a previous project by [helmuthrosales](https://github.com/helmuthrosales).

### Libraries
The [code](https://github.com/dailybicycle/bikeFreq/tree/master/code) employed was built heavily off of pre-existing open source libraries.

#### Radio Library
The [RadioHead Library](https://www.airspayce.com/mikem/arduino/RadioHead/) was used to configure the LoRa shields as either a server or a client, allowing each module to communicate to one another. In principle, all nodes could be deployed as a single type with a uniform code structure, however [this has not yet been investigated fully](./Future-Goals).

This library was developed by [AirSpayce](http://www.airspayce.com) from [Currumbin Waters, QLD, Australia](https://goo.gl/maps/RDdggDg1Ax92sJk37).

#### LED Library
The [Adafruit Neopixel Library](https://github.com/adafruit/Adafruit_NeoPixel) was used to configure the LED proximity indication system.
