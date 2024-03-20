# Sådan sættes det fulde system op

## Step by Step
1. Hent koden til **Raspberry PI** og **Arduino** ned fra dette repository
### PLC
1. Opret en datablock i plc'en og **husk** dens id skal bruges senere
1. Opret et unit row I datablock'en pr station hvor dens offset svare til `((stationId-1)*2)` så station 1 vil ha offseted 0 da `(1-1)*2=0`
### Raspberry PI
> Dette skal foregå på selve raspberry pi'en.
1. Tjek om nodejs er installeret ved at køre `node -v` i en terminal hvis du får et versions nummer tilbage er det installeret eller så kør `sudo apt update` og derefter `sudo apt install nodejs`
1. Installer pnpm ved at skrive `npm install -g pnpm`
1. Åben nu en terminal i mappen hvor src mappen og package.json ligger
1. Kør nu `pnpm install --prod`
1. Rediger den øverste [Eksempel](#Raspberry) del af Raspberry Pi koden så den passer med de rigtige værdier det er også her man ville kunne tilføje flere rfid tags
1. Derefter kør `pnpm build:start` det her vil bygge koden og derefter køre den
### Arduino
1. Opsæt en Arduino efter elektronik opsætnings guide `TODO Link til Arduino elektronik opsætning`
1. Rediger den øverste [(Eksempel)](#Arduino) del af Arduino koden til at matche med de rigtige værdier for de forskelige dele
1. Upload koden med Arduino IDE til Arduino'en [GUIDE](https://support.arduino.cc/hc/en-us/articles/4733418441116-Upload-a-sketch-in-Arduino-IDE)


## Arduino
```C++
// --------------------------------------
// DO NOT CHANGE ANYTHING ABOVE THIS LINE
// IF YOU DO NOT KNOW WHAT YOU ARE DOING
#define stationID 1   // Define an integer constant named stationID and set it to the id of the station

#define WIFISSID "Test"  // Define a string constant named WIFISSID and set it to the wifi SSID
#define WIFIPASS "test1234"  // Define a string constant named WIFIPASS and set it to the wifi password

#define WEBSERVERIP "10.42.0.1" // Define a string constant named WEBSERVERIP and set it to the IP address of the web server
#define WEBSERVERPORT "3000"      // Define an string constant named WEBSERVERPORT and set it to the port of the web server

#define DEBUG true    // Define a boolean constant named DEBUG and set to true or false to enable or disable debug messages
// DO NOT CHANGE ANYTHING BELOW THIS LINE
// IF YOU DO NOT KNOW WHAT YOU ARE DOING
// --------------------------------------
```

## Raspberry
```typescript
// -----------------------------
// DO NOT EDIT ABOVE THIS LINE

// This object maps the RFID tag of a vehicle to its corresponding number
const vehicleTag: { [key: string]: number } = {
    // To add a new vehicle, add a new line with the following format:
    // "TagUID": VehicleNumber
    "e067eb19":  9
}

// The port number for the web server
const WebServerPort = 3000

// The IP address of the PLC
const PLCIP = "192.168.0.1"

// The number of the Datablock in the PLC
const DBNumber = 1
// DO NOT EDIT BELOW THIS LINE
// --------------------------
```
