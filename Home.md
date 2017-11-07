Welcome to the MS-3 Arduino library wiki!

## General information
The Boss MS-3 is a really great product, but it lacks Midi IN functionality so we can't control it externally. Boss does provide Editor/Librarian software, which completely controls the MS-3 through "Midi SysEx over USB". 

This is where the MS3 Library kicks in!

### Asynchonous communication
The downside of using SysEx for communication is that everything is done asynchronous. For example: if you want to query the value of a parameter you have to send the query first, the MS-3 processes this request and adds the response to the list of messages it is sending back. A round-trip can take over 20ms, so you can't wait for it because that will block all I/O for your Arduino during that wait, and even then you could receive an other parameter value as well because that is what the MS-3 already had in it's send queue and because there is no relation between the query and the response.

So, all communication is asynchronous to prevent blocking the Arduino and/or receiving wrong values.

### Sending and querying data to and from the MS-3
Use `write()` to set a parameter value on the MS-3. This adds a query to the send queue, which is sent to the MS-3 by calling `update()` in your main loop. Use `read()` to request the MS-3 to send us the value of a parameter.

You may add queries at any location in your sketch.

Always check if the USB layer and thus the MS-3 is ready for communication using the `isReady()` method before calling the `update()` method to receive data from the MS-3. If there's no data waiting to be picked up, `update()` also sends out any queued queries.

```
void loop() {
    uint8_t status;

    // Check if the MS-3 is listening.
    if ((status = MS3.isReady()) != MS3_NOT_READY) {

        // Act on the MS-3 getting online.
        if (status == MS3_JUST_READY) {
            MS3.begin();
        }

        // Check for incoming data and optionally send queued items.
        uint32_t parameter;
        uint8_t data[1];
        if (MS3.update(parameter, data)) {
            parseData(parameter, data);
        }
    }
}
```

The `parameter` and `data` variables are filled by the `update()` method and can then be easily be parsed in a `parseData()` function.

```
void parseData(uint32_t parameter, uint8_t *data) {
    switch (parameter) {
        case P_PATCH:
            Serial.print(F("Program Change received: "));
            Serial.println(data[0]);
            break;

        default:
            Serial.print(F("Unhandled parameter: 0x"));
            Serial.println(parameter, HEX);
    }
}
```

See the provided example sketches for more options.