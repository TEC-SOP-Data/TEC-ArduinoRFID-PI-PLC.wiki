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




Her ses koden som anvendes på Arduinoen til at kommunikere med web serveren på Raspberry Pien.

Husk at ændre {Host Ip Address} til raspberry pi'ens IP adresse hvis en ny arduino skal konfigureres. Derudover skal {Network Name} og {Network Password} også ændres.


~~~cpp
#include <SoftwareSerial.h>
#include <SPI.h>
#include <MFRC522.h>

#define DEBUG true
#define stationID 1

// WIFI Defines
#define rxPin 5
#define txPin 6

SoftwareSerial esp = SoftwareSerial(rxPin, txPin);

// RFID Defines
#define SSPin 10
#define RSTPin 9

MFRC522 rfid(SSPin, RSTPin);

void setup() {
  pinMode(rxPin, INPUT);
  pinMode(txPin, OUTPUT);

  Serial.begin(9600);
  esp.begin(9600);

  SPI.begin();
  rfid.PCD_Init();

  if(!sendATCommand("AT",2000,"OK")){
    Serial.println("No response from wifi module");
  }

  sendATCommand("AT+RST",1000,"OK");
  sendATCommand("AT+CWMODE=1",1000,"OK");
  sendATCommand("AT+CWJAP=\"{Network Name}\",\"{Network Password}\"",10000,"WIFI CONNECTED");
  sendATCommand("AT+CIPMUX=1",5000,"asdasdas");
}

void loop() {
  String RFIDResponse = GetID();
  if(RFIDResponse!=""){
    sendHTTP(RFIDResponse);
  }
}

void sendHTTP(String cartID){
  if(!sendATCommand("AT+CIPSTART=0,\"TCP\",\"{Host Ip Address}\",3000",3000,"CONNECT")){
    Serial.println("Failed to connect to master");
    return;
  }

  String cmd = "GET /"+String(stationID)+"/"+String(cartID)+" HTTP/1.1\r\nHost: {Host Ip Address}\r\n\r\n";

  sendATCommand("AT+CIPSEND=0,"+String(cmd.length()),5000,">");
  sendATCommand(cmd,5000,"true");
  sendATCommand("AT+CIPCLOSE=0",5000,"CLOSED");
}

bool sendATCommand(String command, int timeout, String expectedResponse) {
  String response = "";
  esp.println(command);
  long int time = millis();
  while ((time + timeout) > millis()) {
    while (esp.available()) {
      char c = esp.read();
      response += c;
      if (response.indexOf(expectedResponse) != -1) {
        if(DEBUG){
          Serial.println(response);
        }
        return true;
      }
    }
  }

  if(DEBUG){
    Serial.println(response);
  }

  return false;
}

String GetID()
{
  if (rfid.PICC_IsNewCardPresent() && rfid.PICC_ReadCardSerial()) { // If a new card is present
    String uidString = "";

    for (byte i = 0; i < rfid.uid.size; i++) {
      uidString += String(rfid.uid.uidByte[i], HEX); // Append each byte of the UID to the string
    }

    Serial.print("UID tag: "); // Display the UID
    Serial.println(uidString);
    rfid.PICC_HaltA(); // Stop reading
    return uidString;
  }
  return "";
}


~~~
