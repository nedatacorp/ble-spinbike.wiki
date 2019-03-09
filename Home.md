Welcome to the ble-spinbike wiki!

This project is about building a "smart" spinbike from a low-cost, standard spinbike, thus saving a lot of money and having a lot of fun building it and riding it. The result is a spinbike that will work with popular on-line virtual exercise applications, such as Zwift and Bkool. This project was developed specifically using Zwift, but should work with any other product that supports standard Bluetooth GATT technology.

Spinbike is a Javascript node.js application that runs on a Raspberry Pi 3 B+. It gathers data from sensors attached to a spinbike and feeds the data over a bluetooth LE connection to client applications, using the Bluetooth LE (Low Energy) GATT protocol. The GATT protocol is recognized by all major online virtual exercise platforms.

This project provides three of the main exercise bike services: Cadence/Speed, Power and Control. Online apps generally require at least Cadence/Speed or Power in order to allow you to connect and participate. Control is optional, and generally involves feeding the bike information about wind speed, road resistance and grade so it can adjust the effort required by the rider. You can build as much or as little as you want.
