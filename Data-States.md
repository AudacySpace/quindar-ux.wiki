The state of data in Quindar widgets is visually coded at a global level (consistent across all widgets). The following states are identified:


| Scenario                                 | Data Status | Data Color |
| ---------------------------------------- | --------- | ------------ |
| Quindar GUI is not connected to the server / backend                                       | disconnected | grey        |
| Quindar GUI is connected to the server, but the server is not streaming any data           | stale  | blue        |     
| Quindar GUI is connected to the server and the data item has triggered an alarm threshold  | alarm | red       | 
| Quindar GUI is connected to the server and the data item has triggered a caution threshold         | caution | orange        | 
| Quindar GUI is connected to the server and the data is being received        | healthy | green       | 
