## Commands

# Request Input/Holding Registers

Request the values for a range of ModBus registers. 
``index`` is the zero-based index of the first register. 
``count`` specified the number of register to retrieve.
If ``command`` is **readinputregisters**, input registers are returned. Alternatively, **readholdingregisters** will return the values of holding registers instead.

The example below will request input registers 1000 - 1124:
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