### Hardware

This project utilizes a hardware module composed of a [Dragino LoRa Shield](https://www.dragino.com/products/module/item/102-lora-shield.html) mounted on an [Arduino Uno](https://store.arduino.cc/usa/arduino-uno-rev3), mounted on a [bicycle](https://en.wikipedia.org/wiki/Bicycle).

The Dragino LoRa shield is shipped with an external antenna. This antenna was used in the first field test, but upgraded in the second field test with these stronger antennae:  
*    [Linx HDP Series Antenna](https://github.com/dailybicycle/diy_intranet/blob/master/images/ant-8_9-hdp-ccc-1316698.pdf)
*    [Linx OC Series Antenna](https://github.com/dailybicycle/diy_intranet/blob/master/images/ant-916-oc-lg-ccc-1659418.pdf)


**Alert System**

The alert system uses [Adafruit Flora Neopixels](https://www.adafruit.com/product/1260).

***

### Libraries
**Radio Library**

The [RadioHead Library](https://www.airspayce.com/mikem/arduino/RadioHead/) was used to configure the LoRa shields as servers and clients.

**LED Library**

The [Adafruit Neopixel Library](https://github.com/adafruit/Adafruit_NeoPixel) was used to configure the LED alert system
