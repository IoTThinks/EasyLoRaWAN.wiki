## Dragino LSN50
To use Dragino LSN50 as LoRaWAN node
* Manual: [Dragio LSN50 UserManual 1.6.2](http://www.dragino.com/downloads/downloads/LSN50-LoRaST/LSN50_LoRa_Sensor_Node_UserManual_v1.6.2.pdf) and 
[LSN50_LoRa_Sensor_Node_UserManual_v1.6.2.pdf](https://github.com/IoTThinks/EasyLoRaWAN/files/4569346/LSN50_LoRa_Sensor_Node_UserManual_v1.6.2.pdf)
* Hardware is Dragino LSN50 v1.0: https://wiki.dragino.com/index.php?title=Lora_Sensor_Node-LSN50
* Internal LoRaST module: https://wiki.dragino.com/index.php?title=LoRa_ST
* **All firmware and manuals for LoRaST: http://www.dragino.com/downloads/index.php?dir=LSN50-LoRaST/**

![image](https://user-images.githubusercontent.com/29994971/80895239-c60baf80-8d0c-11ea-9780-17d1db9850da.png)

![image](https://user-images.githubusercontent.com/29994971/80895246-cb68fa00-8d0c-11ea-8de8-b321968197ff.png)

## 1. Hardware
### 1.1 Pin locations
![EasyLoRaLowPowerNode-Pinout](https://user-images.githubusercontent.com/29994971/63254888-bfccc480-c29e-11e9-83df-536f730e591d.png)

### 1.2 Pin mapping for STM32L072CZT6 (used by LSN50)
Original at https://github.com/dragino/Lora/blob/master/LoRaST/v1.0/LoRa%20ST%20v1.0_Sch.pdf
![stm32L0](https://user-images.githubusercontent.com/29994971/55408675-b3173080-558a-11e9-8747-4baf99477c76.jpg)

## 2. Connect to hardware
### 2.1 Use STLink v2 to upload code / firmware
#### STLink v2 USB
Driver is at https://www.st.com/en/development-tools/st-link-v2.html#tools-software
![stlink](https://user-images.githubusercontent.com/29994971/55932515-38b67280-5c54-11e9-85ab-d6fdeee5cf2b.png)

#### Pin mapping
* LSN50 -> STLink v2
* PA14 -> SWCLK
* PA13 -> SWDIO. NOTE: NEXT TO PA13 is PB14. WE NEED PA14!!!
* VCC -> 3.3+
* GND -> GND

![IMG_5387](https://user-images.githubusercontent.com/29994971/61577999-d655f380-ab19-11e9-9e19-86551319ea89.JPG)

Switch of LSN50 is ISP to upload code.
It's recommended to remove UART TTL USB before uploading code via STLink

STLink v2 will show up in USB Device, not Ports (COM & LPT)
![image](https://user-images.githubusercontent.com/29994971/61578026-698f2900-ab1a-11e9-9233-5b52c1c0e661.png)

### 2.2 Use UART to debug
![uart](https://user-images.githubusercontent.com/29994971/55932615-a06cbd80-5c54-11e9-8495-a97811dfcb39.jpg)

* LSN50 -> CP1202 USB TTL
* GND -> GND
* PA2 -> RX
* PA3 -> TX

## 3. Update LoRaWAN firmware
* STM32 Flasher: https://www.st.com/en/development-tools/flasher-stm32.html
* Use USB UART TTL to upload: Plug in battery, switch to ISP and reset board
* After finish uploading, swith to Flash and reset board to run.

![image](https://user-images.githubusercontent.com/29994971/81033508-22620100-8ebe-11ea-8f52-723af007b8b3.png)

![image](https://user-images.githubusercontent.com/29994971/81033640-8ab0e280-8ebe-11ea-9c46-5727c92ccb82.png)

Select the first one.

![image](https://user-images.githubusercontent.com/29994971/81033710-cd72ba80-8ebe-11ea-8826-8d1376b197f4.png)

![image](https://user-images.githubusercontent.com/29994971/81033745-ec714c80-8ebe-11ea-9ef2-e95fc75bb766.png)

![image](https://user-images.githubusercontent.com/29994971/81033776-04e16700-8ebf-11ea-8ec6-2f6f0f154ce7.png)

![image](https://user-images.githubusercontent.com/29994971/81033784-0f9bfc00-8ebf-11ea-9d25-7257902e84a0.png)

## 4. Programming guides
### 3.1 AT Commands
References:
* All LoRaST references: http://www.dragino.com/downloads/index.php?dir=LSN50-LoRaST/
* LSN50 AT Commands v1.6.3: http://www.dragino.com/downloads/downloads/LSN50-LoRaST/DRAGINO_LSN50_AT_Commands_v1.6.3.pdf and [DRAGINO_LSN50_AT_Commands_v1.6.3.pdf](https://github.com/IoTThinks/EasyLoRaWAN/files/4569358/DRAGINO_LSN50_AT_Commands_v1.6.3.pdf)

Use UART TTL
* Speed **9600**
* Data 8 bit, Parity none, Stop bits 1, Flow control none.
![image](https://user-images.githubusercontent.com/29994971/81036936-25afb980-8ecb-11ea-8aa7-abdb50a04229.png)

To join ABP into Single channel gateway
* AT+FDR Reset Parameters to Factory Default, Keys Reserve
* AT+NJM=0 Set to ABP mode
* AT+ADR=0 Set the Adaptive Data Rate Off
* AT+DR=2 Set Data Rate (SF10, 125Khz)
* AT+TDC=300000 Set transmit interval to 5 minutes
* AT+CHS=433175000 Single channel mode
* AT+RX2FQ=433175000 Frequency for RX2
* AT+DADDR=? Get Device Address to 26 01 1A F1
* AT+CFM=1 ConfirmedDataUp
* ATZ Reset MCU

LoRaWAN Frequency - Use Channel 0
* { 433175000, 125, 7, 12, 433175000, 125, 7, 12},			// Channel 0, 433.175 MHz/125 primary
* { 433375000, 125, 7, 12, 433375000, 125, 7, 12},			// Channel 1, 433.375 MHz primary
* { 433575000, 125, 7, 12, 433575000, 125, 7, 12},			// Channel 2, 433.575 MHz primary
* { 433775000, 125, 7, 12, 433775000, 125, 7, 12},			// Channel 3, 433.775 MHz primary
* { 433975000, 125, 7, 12, 433975000, 125, 7, 12},			// Channel 4, 433.975 MHz primary
* { 434175000, 125, 7, 12, 434175000, 125, 7, 12},			// Channel 5, 434.175 MHz primary
* { 434375000, 125, 7, 12, 434375000, 125, 7, 12},			// Channel 6, 434.375 MHz primary
* { 434575000, 125, 7, 12, 434575000, 125, 7, 12},			// Channel 7, 434.575 MHz primary
* { 434775000, 125, 7, 12, 434775000, 125, 7, 12}			// Channel 8, 434.775 MHz primary

Data rate - Use DR2
* https://docs.exploratory.engineering/lora/dr_sf/

![image](https://user-images.githubusercontent.com/29994971/81059068-ecdb0900-8ef9-11ea-8381-2255424d82b0.png)
