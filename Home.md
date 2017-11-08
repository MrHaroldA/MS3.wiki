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

The `update()` method checks the MS-3 and USB status, and handles all communication. If there's no data to be picked up, `update()` also sends out any queued queries.

```
void loop() {

    // The MS-3 library stores the parameter and data in these variables.
    uint32_t parameter = 0;
    uint8_t data[1] = {};

    // Check the state of the MS-3.
    switch (MS3.update(parameter, data)) {

        // Set the MS-3 to editor mode.
        case MS3_JUST_READY:
            MS3.begin();
            break;

        // Parse the incoming data.
        case MS3_DATA_RECEIVED:
            parseData(parameter, data);
            break;
    }
}
```

The `parameter` and `data` variables are filled by the `update()` method when data is received and can then be easily be parsed in a custom `parseData()` function.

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