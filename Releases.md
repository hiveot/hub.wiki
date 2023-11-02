# Releases

## 2023.12: planned
* openweathermap - Weather service protocol binding

## 2023.11: zwave and UI - In progress
* hivelib - typescript library (hive.ts repo)
* zwavejs - zwave protocol binding using zwavejs (hive.ts repo)
* hiveoview - dashboard viewer for web browsers (hive.ts repo)

---
## 2023.10-alpha: Adding core services:
* Directory service - store of TD documents of discovered devices
* History service - store events
* State service - settings storage for devices, services and users
* ipnet - basic network scanner binding for discovery of devices on the local network
* isy99x - basic ISY99 gateway protocol binding for INSTEON sensors and switch
---
## 2023.9-pre alpha: Adding core services; CLI
* Launcher service for managing running services 
* IdProv provisioning service for onboarding devices and services
* Hubcli commandline interface
* OwServer 1-wire protocol binding
---
## 2023.8-pre alpha: Messaging Core
* pubsub for NATS and MQTT
* Authentication and Authorization
* RPC for services
* Golang client library
* Documentation
---


### Future Considerations   
1. idprov - add monitor for rogue DNS-SD provisioning services
1. ipnet - add snmp support
1. locate - Locate people and devices
1. rules - Automation rules service
1. notify - Notification service using email, SMS, VoIP
1. lora - LoraWan protocol binding
1. coap - CoAP protocol binding
1. zigbee - Zigbee protocol binding
1. certs - add LetsEncrypt certificate management integration
1. bridge - Bridge service to share data between Hubs
1. Android native application
1. motioncam - Camera motion detection service
1. hiveai - HiveAI service applying learning to IoT data
1. sayit - Speech interface
