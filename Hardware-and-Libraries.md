The spirit of DIY was integral to the development of this project and as such the materials employed, both physical and digital, were sourced from diverse spectrum of origins.

### Primary Module
This project utilizes a hardware module composed of a [Dragino LoRa Shield](https://wiki.dragino.com/index.php?title=Lora_Shield) operating on an [Arduino Uno](https://store.arduino.cc/usa/arduino-uno-rev3).  

<img src="images/Dragino_LoRa.png" width="300"/>|<img src="images/Arduino_Uno.png" width="300"/>
:-------------------------:|:-------------------------:
*Dragino LoRa Shield*  |  *Arduino Uno*

These materials were loaned by [Austin Wade Smith](https://www.are.na/austin-wade-smith) and retrieved by bicycle from a nearby neighborhood in Brooklyn, NY, where at a prearranged time they were left in mailbox in box labeled "LORA". 


### Antennas
The stock antenna shipped with the Dragino LoRa shield is equipped with omnidirectional external antenna:
*    [Linx HDP Series Antenna](https://www.mouser.com/datasheet/2/238/ant-8_9-hdp-ccc-1316698.pdf)
*    [Linx OC Series Antenna](https://www.mouser.com/datasheet/2/238/ant-916-oc-lg-ccc-1659418.pdf)

### Proximity indication
The alert system uses [Adafruit Flora Neopixels](https://www.adafruit.com/product/1260).

# Libraries
https://github.com/dailybicycle/bikeFreq/tree/master/code
### Radio Library
The [RadioHead Library](https://www.airspayce.com/mikem/arduino/RadioHead/) was used to configure the LoRa shields as servers and clients, allowing each module to communicate to one another.

### LED Library
The [Adafruit Neopixel Library](https://github.com/adafruit/Adafruit_NeoPixel) was used to configure the LED alert system.
