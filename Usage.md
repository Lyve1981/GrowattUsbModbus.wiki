As there are too many different inverters with varying ModBus registers, I kept this project generic. You can request register values via MQTT, the response will be a register => value map as json. Mapping these registers to useful values is on your own. I use Node-RED to do this, I'm gonna commit the Node-RED flow soon.

The ESP communicates via MQTT in json format. Once you've installed everything, you can send an MQTT message to request a set of ModBus register from your Growatt inverter. Example:
Publish to ``energy/gromodbus/request``
```
{
   "command": "readinputregisters",
   "index": 1000,
   "count": 125
}
```

The ESP will respond with a message such as this upon success:
``energy/gromodbus/response``
```
{
  "status": "ok",
  "request": {
    "command": "readinputregisters",
    "index": 100,
    "count": 25
  },
  "data": [
    100,
    101,
    102,
    ......
  ],
  "timestamp": 1151448
}
```

In case of an error, an error response is returned:
``energy/gromodbus/response``
```
{
   "status":"error",
   "request":{
      "command":"readinputregisters",
      "index":3093,
      "count":3
   },
   "error":"Failed to read modbus registers, error code 1 - Modbus protocol illegal function exception.",
   "timestamp":1227115
}
```