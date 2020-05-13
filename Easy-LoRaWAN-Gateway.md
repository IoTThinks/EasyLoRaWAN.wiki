## Goals
* Based on https://github.com/things4u/ESP-1ch-Gateway
* Add improvement for more simplicity, UI and UX

## Ref:
* https://www.thethingsnetwork.org/forum/t/the-future-of-single-channel-gateways/6590

## Build
* ESP32 standard libraries

Unzip
* When unpacking the source at github: Copy the content of the "src" directory to the Aruino IDE "ESP-sc-gway" directory and copy the contents of the "lib" to the Arduino IDE "libraries" directory;
* Arduino IDE "libraries" directory: C:\Users\<username>\Documents\Arduino\libraries

## Configure
LoRaWAN Frequency - Use Channel 0
* **{ 433175000, 125, 7, 12, 433175000, 125, 7, 12},			// Channel 0, 433.175 MHz/125 primary**
* { 433375000, 125, 7, 12, 433375000, 125, 7, 12},			// Channel 1, 433.375 MHz primary
* { 433575000, 125, 7, 12, 433575000, 125, 7, 12},			// Channel 2, 433.575 MHz primary
* { 433775000, 125, 7, 12, 433775000, 125, 7, 12},			// Channel 3, 433.775 MHz primary
* { 433975000, 125, 7, 12, 433975000, 125, 7, 12},			// Channel 4, 433.975 MHz primary
* { 434175000, 125, 7, 12, 434175000, 125, 7, 12},			// Channel 5, 434.175 MHz primary
* { 434375000, 125, 7, 12, 434375000, 125, 7, 12},			// Channel 6, 434.375 MHz primary
* { 434575000, 125, 7, 12, 434575000, 125, 7, 12},			// Channel 7, 434.575 MHz primary
* { 434775000, 125, 7, 12, 434775000, 125, 7, 12}			// Channel 8, 434.775 MHz primary

Data rate
* https://docs.exploratory.engineering/lora/dr_sf/
* Use DR2 => SF10 => To change to SF9?
* _RX2_SF 9

![image](https://user-images.githubusercontent.com/29994971/81059068-ecdb0900-8ef9-11ea-8381-2255424d82b0.png)