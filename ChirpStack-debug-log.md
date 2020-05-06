## Inside ChirpStack SSH
Ref: https://www.chirpstack.io/application-server/integrate/sending-receiving/mqtt/
* mosquitto_sub -t "gateway/a84041181b99ffff/command/down" -v 
* mosquitto_sub -t "application/1/device/+/rx" -v 
* mosquitto_sub -t "application/1/device/+/rx" -v
application/1/device/a840410001818163/rx {"applicationID":"1","applicationName":"Easy_LoRaWAN_Application_01","deviceName":"LSN50_01","devEUI":"a840410001818163","txInfo":{"frequency":2872053760,"dr":2},"adr":false,"fCnt":2,"fPort":2,"data":"DUUAAAF1gP////8=","object":{"cs_temp":25}}

* mosquitto_sub -t "application/1/device/+/+" -v
application/1/device/a840410001818163/ack {"applicationID":"1","applicationName":"Easy_LoRaWAN_Application_01","deviceName":"LSN50_01","devEUI":"a840410001818163","acknowledged":false,"fCnt":84}

* mosquitto_sub -t "application/1/device/a840410001818163/ack" -v

