## LoRaWAN Frequencies

### EU433 - MORE POPULAR
References
* https://wiki.dragino.com/index.php?title=Connect_to_TTN#How_To_add_other_frequency_band_such_as_EU433
* https://github.com/the-louie/arduino-lmic/blob/louie-add-naive-eu433-support/src/lmic/lorabase.h#L121
* https://github.com/RAKWireless/rak_common_for_gateway/blob/master/lora/rak2245/global_conf/global_conf.eu_433.json#L24

Setting
* enum { EU433_F1 = 433175000,      // g1   SF7-12
* EU433_F2 = 433375000,      // g1   SF7-12 FSK SF7/250
* EU433_F3 = 433575000,      // g1   SF7-12
* EU433_F4 = 433775000,      // g2   SF7-12
* EU433_F5 = 433975000,      // g2   SF7-12
* EU433_F6 = 434175000,      // g3   SF7-12
* EU433_J4 = 434375000,      // g2   SF7-12  used during join
* EU433_J5 = 434575000,      // g2   SF7-12   ditto
* EU433_J6 = 434775000,      // g2   SF7-12   ditto

* };
* enum { EU433_FREQ_MIN = 433050000,
* EU433_FREQ_MAX = 434900000 };

### EU433 - TO BE DELETED
* **{ 433100000, 125, 7, 12, 433100000, 125, 7, 12}, // Channel 0, 433.1 MHz/125 primary**
* { 433300000, 125, 7, 12, 433300000, 125, 7, 12}, // Channel 1, 433.3 MHz/125 mandatory and (SF7BW250)
* { 433500000, 125, 7, 12, 433500000, 125, 7, 12}, // Channel 2, 433.5 MHz/125 mandatory
* { 432100000, 125, 7, 12, 432100000, 125, 7, 12}, // Channel 3, 432.1 MHz/125 Optional
* { 432300000, 125, 7, 12, 432300000, 125, 7, 12}, // Channel 4, 432.3 MHz/125 Optional
* { 432500000, 125, 7, 12, 432500000, 125, 7, 12}, // Channel 5, 432.5 MHz/125 Optional
* { 432700000, 125, 7, 12, 432700000, 125, 7, 12}, // Channel 6, 432.7 MHz/125 Optional
* { 432900000, 125, 7, 12, 432900000, 125, 7, 12}, // Channel 7, 432.9 MHz/125 Optional
* { 433800000, 125, 7, 12, 433800000, 125, 7, 12}, // Channel 8, 433.9 MHz/125 FSK Only
* **{ 0, 0 , 0, 0, 434525000, 125, 9, 9} // Channel 9, 434.5 MHz/125 for RX2 responses SF9(10%)**
* // TTN defines an additional channel at 434.525 MHz using SF9 for class B. Not used