## Welcome to the Arduino_DS2401 wiki!

To get started using this library you first have to include it in your sketch.

And initalize the library:

`DS2401 ds24() takes one parameter. This is the reference to the OneWire class`

Se example for more details.

### There are 4 public functions
* init()
* GetSerial()
* Refresh()
* isDS2401()

`init() has to my called once, best is to do this in setup`

`GetSerial() returns the serialnumber as a string if the DS2401 is present on the OneWire Bus and CRC check is OK`

`Refresh() refreshes all the data fetched from the IC and checks if IC is present and the CRC`

`isDS2401() return a boolean. true if DS2401 IC is present or false is DS2401 IC is not present on the OneWire Bus`