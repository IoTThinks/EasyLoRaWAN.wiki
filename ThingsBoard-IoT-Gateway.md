## Installation
* Ref: https://thingsboard.io/docs/iot-gateway/install/deb-installation/

Download
* wget https://github.com/thingsboard/thingsboard-gateway/releases/latest/download/python3-thingsboard-gateway.deb

Install
* sudo apt install ./python3-thingsboard-gateway.deb -y

Enable
* sudo systemctl enable thingsboard-gateway

Status
* sudo systemctl status thingsboard-gateway

Restart
* sudo systemctl restart thingsboard-gateway

## Configuration
Ref: https://thingsboard.io/docs/iot-gateway/configuration/

Directory:
* Config: /etc/thingsboard-gateway/config 
* Extension: /var/lib/thingsboard_gateway/extensions
* Log: /var/log/thingsboard-gateway

Multi-tenancy
* http://v14.thingsboard.io/docs/iot-gateway/multi-tenant-configuration/

## MQTT Connector
* https://thingsboard.io/docs/iot-gateway/config/mqtt/#server-side-rpc-commands

## Basic Linux commands
* List a directory: ls /etc/thingsboard-gateway/config 
* View a file: less /etc/thingsboard-gateway/config/file.txt
* Edit a file: https://www.howtoforge.com/vim-basics