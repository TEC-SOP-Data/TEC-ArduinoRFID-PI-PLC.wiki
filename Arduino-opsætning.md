Arduino og RFID forbindelse
![Arduino Circuitboard](https://github.com/Denpas404/TEC-ArduinoRFID-PI-PLC/blob/main/RFID%20Circuit.PNG)
Her ses vores opsætning af Arduinoen forbundet til RFID sensoren. Udover RFID sensoren skal Arduinoen også forbindes til Wifi-Modulet for at kommunikere med raspberry pi. Først skulle vi dog give wifi-modulet noget firmware, hertil brugte vi en programmerings adapter.

Wifi-Modul og Programmerings Adapter
![](https://github.com/Denpas404/TEC-ArduinoRFID-PI-PLC/blob/main/ESP8266%20Flasher.png)
På billedet ses 2 moduler, her repræsentere det øverste modul programmerings adapteren og det nederste wifi-modulet.


Her skal der evt en blok code til arduino koden

[Github Repo til esp01 2866 firmware](https://github.com/binaryupdates/esp01-firmware)

AT Command til at skifte baudrate:

AT+UART_DEF=9600,8,1,0,0

Her sættes baudraten til 9600 da dette er en mere stabil hastighed for Arduinoen

Standard baudraten for Wifi-modulerne er på 115200, og man skal her indstille sin serial monitor i Arduino IDE til dette for at kunne se AT response fra Wifi-modulet. Efter man har skiftet baudraten skal man så igen indstille serial monitor til at kigge på 9600 baud rate.