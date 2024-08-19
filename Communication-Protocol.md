This page documents the communication protocol between an Anova Precision Cooker sous vide and a Bluetooth host like a phone or computer.

# Connection
- Bluetooth LE
- Device name: `Anova`
- Pairing code: `0000`
- [GATT (Generic Attribute Profile)](https://learn.adafruit.com/introduction-to-bluetooth-low-energy/gatt)
- Service: `0xffe0` (UUID: `{0000ffe0-0000-1000-8000-00805f9b34fb}`)
- Characteristic: `0xffe1` (UUID: `{0000ffe1-0000-1000-8000-00805f9b34fb}`)
- Request-response model
    - Requests are fire-and-forget writes to the characteristic's value
    - Responses are value change notifications from the characteristic
    - Responses are not explicitly correlated to requests using a unique request ID or inline response, so concurrent requests must be sent in serial (must not overlap in time) instead of being sent in parallel, so you can tell which response goes to which request
- All values are transmitted as ASCII strings terminated with a carriage return (CR, \r, `0x0d`)

# Commands
The first line is the request, and the second line is an example response.

## Temperature

### Unit
#### Get
```text
read unit
```
```text
f
```

### Desired temperature

#### Get
```text
read set temp
```
```
145.0
```
Uses the unit returned by [`read unit`](#get).

#### Set
```text
set temp 135
```
Uses the unit returned by [`read unit`](#get).
```text
135.0
```

### Actual temperature
#### Get
```text
read temp
```
```text
73.4
```
Uses the unit returned by [`read unit`](#get).

## Running state
### Get
```text
status
```
```text
stopped
```
🛠 Need to investigate: requires a pot of water because the sous vide refuses to start if it's not submerged

### Start
```text
start
```
```text
start
```

### Stop
🛠 Need to investigate: requires a pot of water because the sous vide refuses to start if it's not submerged

## Timer
### Set
```text
set timer 10
```
The argument is the number of minutes.
```text
10
```

### Start
```text
start time
```
🛠 Need to investigate: there doesn't seem to be a response to this request.

### Stop
```text
stop time
```
```text
stop time
```