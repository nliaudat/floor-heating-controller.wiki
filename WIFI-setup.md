Wifi setup can be done without hard config be enabling [AP mode](https://esphome.io/components/wifi.html?highlight=wifi) and [MQTT Client](https://esphome.io/components/mqtt.html?highlight=mqtt) the same way.

For webserver, it's disabled by default but you could enable it in config.yaml 
```
web_server:
  port: 80  
```
It enable the [REST API](https://esphome.io/web-api/index.html?highlight=rest) too, so the automation can be controlled by openhab or others.