# Problemformulering

Vi har fået stillet en opgave af Automatikafdelingen, hvor vi skal implementere en RFID scanner på deres transportbånds stationer. På transportbåndet køre der nogle vogne, hvor RFID chips skal sættes fast på. RFID scanneren skal kunne læse RFID chippen mens vognen køre. RFID scanneren skal sende data til Automatikafdelingens PLC, hvor de derefter kan styre hvad der skal ske med vognen.

Der er 3 stationer som alle skal have en RFID scanner. Desuden skal der være mulighed for at opskalere mængden af RFID scannere.




# Løsningsforslag
For at løse dette projekt, har vi valgt at tilkoble RFID scannerene en Arduino og et wifi-modul/ethernet shield, som skal kommuniker med en raspberry pi. Raspberry pi'en skal derefter kommunikere med PLC'en. Dette sker formegentlig igennem en webserver, som sender POST requests til at PLC'en.

* Wifi-Modul: esp-01 8266
* Arduino: Arduino Uno
* Ethernet Shield: Arduino W5100 Ethernet Shield R3
* Raspberry Pi: Raspberry Pi 4