The state of data in Quindar widgets is visually coded at a global level (consistent across all widgets). The following states are identified:

* The Quindar GUI is not connected to the server / backend.
    * Data Status is disconnected with data color displayed in grey.

* The Quindar GUI is connected to the server, but the server is not streaming any data.
    * Data Status is stale with data color displayed in blue.

* The Quindar GUI is connected to the server and the data item has triggered an alarm threshold.
    * Data Status is alarm with data color displayed in red.

* The Quindar GUI is connected to the server and the data item has triggered a caution threshold.
    * Data Status is caution with data color displayed in orange.

* The Quindar GUI is connected to the server and the data is being received.
    * Data Status is healthy with data color displayed in green.
