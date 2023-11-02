### Alpha-1 Feature Road Map - Core Services [In Progress]
1. ~~certs - Certificate management for CA and server certificates~~ [done]
2. ~~directory - directory service for serving TDs (Thing Descriptions) to users~~ [done]
3. ~~history - history service for serving event history~~ [done]
4. ~~idprov - Provisioning service for dynamic provisioning Thing devices~~ [done]
5. ~~state - state service for storing client state in a key-value store~~ [done]
7. hiveoview - dashboard viewer for web browsers (in plugins.js repo)
   1. Messaging websocket support 
   1. Base view with web server; auth password/token login
   1. Admin View
      1. Client management Panel
      1. Provisioning Panel
      1. Launcher Panel
   1. Directory View: Agents and Things
      1. List of Agents and Things
      2. Thing Config View (for operators+)
   1. History View
   1. Dashboard view
      1. Thing value selector
      1. Card tile
      1. List tile
      1. Graph tile
      2. Image tile
   

### Alpha-2 Feature Road Map - Protocol Binding Plugins [In progress]
1. ~~owserver - OWServer 1-wire protocol binding~~ [done]
1. ~~ipnet - network scanner binding for information on devices on the local network~~ [done]
1. zwavejs - ZWave protocol binding  (plugins.js repo)
1. ~~isy99x - ISY99 legacy Insteon protocol binding~~ [done] 
1. openweathermap - Weather service protocol binding

### Future Releases For Consideration Road Map  
1. hiveotea - bubbletea based console user interface
1. locate - Locate people and devices
1. idprov update - add monitor for rogue DNS-SD provisioning services
2. netscan update - add snmp support
1. rules - Automation rules service
1. notify - Notification service using email, SMS, VoIP
1. lora - LoraWan protocol binding
1. coap - CoAP protocol binding
1. zigbee - Zigbee protocol binding
1. certs - add LetsEncrypt certificate management integration
1. bridge - Bridge service to connect Hubs
1. Android native application
1. motioncam - Camera motion detection service
1. hiveai - HiveAI service applying learning to IoT data
1. sayit - Speech interface


### Pre-Alpha Road Map - Messaging Core [complete] 
1. ~~natscore - Core using nats message bus~~ [done]
2. ~~mqttcore - Core using mqtt message bus~~ [done]
3. ~~auth - Authentication management of devices, services and users~~ [done]
4. ~~auth - Authorization for message bus access~~ [done]
5. ~~lib - Golang client library~~ [done]
6. ~~hubcli - CLI for Hub administration~~ [done]
7. ~~Launcher service for running and monitoring plugins~~ [done]
8. ~~Update documentation~~ [done]
   * [HiveOT Overview](https://hiveot.github.io/)
   * [HiveOT design overview](docs/hiveot-design-overview.md) 
   * [Thing TDs](docs/README-TD.md)

