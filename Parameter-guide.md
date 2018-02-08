## SysEx over USB
The Boss MS-3 talks "SysEx over USB" from the Editor/Librarian to the MS-3. This can easily be sniffed by using a tool like [MIDIOX](http://www.midiox.com/).

## Boss/Roland SysEx messages
All SysEx messages have the same form, as is explained perfectly over at the [Katana Midi Bridge](https://github.com/snhirsch/katana-midi-bridge/blob/master/doc/katana_sysex.txt) project perfectly.

Note: the model ID of the MS-3 is `F0 41 00 00 00 00 3B`.
```
1. All Boss sysex messages start with a prefix of:

F0 41 00 00 00 00 33
   |  |  ----------- Model ID
   |  |__ Device ID
   |
   |_____ Mfr ID = Roland

2. Operation Type

11 - Query parameters
12 - Set parameters

Note:  So, all query sysex messages begin with this prefix:

       F0 41 00 00 00 00 33 11

       and all data setting messages begin with:

       F0 41 00 00 00 00 33 12

==

3. Parameter Address    

                        xx xx xx xx (4 bytes)

==

4a. If operation is query, next is max offset + 1

    Note: This is a range limit and not necessarily the byte
          count. The device can and will skip areas where no parms are
          defined and thus may return fewer bytes than expected.

                        yy yy yy yy (4 bytes)

4b. If operation is set, next N bytes are data.

                        aa bb cc .. zz

==

5. Next to last byte is checksum        CC

   (See below for algorithm)

==

6. Last is always sysex terminator:  F7 

==

All of the parameters documented below are in the form:

xx xx xx xx --> yy (,zz..)
-----------     ----------
   |                |
   |___ Address     |___ Data (Most, but not all, are single byte)

** Prefix, checksum and Terminator are never shown. **
```
## Handshake and Editor Mode
The Editor/Librarian sends two handshakes before putting the MS-3 into editor mode.

`F0 7E 00 06 02 41 3B 03 00 00 00 00 00 00 F7`
`F0 7E 00 06 02 41 3B 03 00 00 00 00 00 00 F7`

The editor mode can be triggered by setting `7F 00 00 01` to `1`.

## MS-3 Parameters

### Effect toggles
These can be set to on `1` or off `0`.
```
FX1  60 00 00 30
MOD1 60 00 04 30
L1   60 00 00 20
L2   60 00 00 21
L3   60 00 00 22
FX2  60 00 02 29
MOD2 60 00 05 1E
DLY  60 00 06 10
REV  60 00 06 30
NS   60 00 06 56
SOLO 60 00 0B 02
CTL1 60 00 0B 05
CTL2 60 00 0B 06
```