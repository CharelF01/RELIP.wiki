This project was a task for Bâtiment Public in Luxembourg.
The electrical meters in Luxembourg are smart ("Smarty meter") and send out the data via a P1 Port (RJ12). This data is encrypted and sent out via serial.
The client wanted the decrypted data from the "Smarty meter" to be accessible via Modbus TCP and RTU.
Furthermore, the device needed to be easily configurable by the end user to enter the decryption key and parameters for the RTU or TCP over Ethernet or WiFi connection.

The device is configurable by the end user via a small webpage, accessible on the Access Point of the device under the IP 192.168.168.168. There you can enter all the necessary data and if something is missing there will be a prompt warning you that the data is incomplete.
If the device needs to be reconfigured, it needs to be restarted and can be reset over the same webpage for the first 2 minutes after the restart. After that the access point and webpage close.

When everything is configured correctly, it will send out data via the selected Modbus when data is requested.