## Connection
- Bluetooth LE
- Device name: `Anova`
- Pairing code: `0000`
- GATT (Generic Attribute Protocol)
- Service: `0xffe0`
- Characteristic: `0xffe1`
- Request/response model
    - Requests are fire-and-forget writes to the characteristic value
    - Responses are value change notifications
    - Responses are not correlated to requests, so concurrent requests must be sent in serial (must not overlap in time) instead of sent in parallel, so you can tell which response goes to each request
- All values are transmitted as ASCII strings terminated with a carriage return (CR, \r, 0x0d)

## Commands
The first line is the request, and the second line is an example response.

### Get temperature unit
```text
read unit
```
```text
f
```

### Get desired temperature
```text
read set temp
```
```
145.0
```

### Get actual temperature
```text
read temp
```
```text
73.4
```

### Is the sous vide running?
```text
status
```
```text
stoppped
```

### Start running
```text
start
```
```text
start
```