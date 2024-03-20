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

### Tilføj nye RFID kort til systemet.
> Dette skal foregå på selve raspberry pi'en
1. Åben terminal og gå til /home/admin/Desktop/snap7+web ```cd /home/admin/Desktop/snap7+web ```
2. åben visual studio code i denne mappe ```code .```
3. åben en terminal inde i visual studio code og start derefter webserveren med denne commando: ``` pnpm start ```
4. I index.ts filen, find det sted hvor der er defineret en række RFID kort. disse fremgår som en tekst streng efterfuldt af et tal.

```
// This object maps the RFID tag of a vehicle to its corresponding number
const vehicleTag: { [key: string]: number } = {
    // To add a new vehicle, add a new line with the following format:
    // "TagUID": VehicleNumber
    "e067eb19":  9,
    "e951ao51": 10,
}
```

strengen : "e951ao51" er kortets ID og tallet er den integer vi sender til plc'en for at beskrive hvilket kort det er.

5. Scan det nye kort på en arduino station der er sat op. du vil nu kunne se noget tekst i terminalen inde i visual stuido code.

6. Kopier teksten i visual studio code's terminal der representere korters id eg. ``` "e951ao51" ```. og sæt det ind sammen med de andre id'er og tal. skriv desuden et tal efter ID'et separeret med kolon. tallet skal være det næste tal i rækken, så hvis der allerede er 4 kort oprettet med tallene 1, 3, 4. skal det næste tal være 5.
eksempel på indsat data:

```
// This object maps the RFID tag of a vehicle to its corresponding number
const vehicleTag: { [key: string]: number } = {
    // To add a new vehicle, add a new line with the following format:
    // "TagUID": VehicleNumber
    "e067eb19":  9,
    "e951ao51": 10,
    "a29ta591": 11, // newly inserted data to the left
}
```

7. Gem ændringerne i index.ts (tryk ctrl + s).

8. nu burde det nye kort være registreret. (genstart evt. raspberry pi og arduino'erne hvis det ikke virker).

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
