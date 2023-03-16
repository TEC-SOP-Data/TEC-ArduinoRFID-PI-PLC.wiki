# Sådan sættes det fulde system op

## Step by Step
1. Hent koden til **Raspberry PI** og **Arduinoen** ned fra dette repository
### Arduino
2. Opsæt en Arduino efter elektronik opsætnings guide `TODO Link til Arduino elektronik opsætning`
3. Rediger den øverste [(Eksempel)](#Arduino) del af Arduino koden til at matche med de rigtige værdier for de forskelige dele
4. Upload koden med Arduino IDE til Arduino'en [GUIDE](https://support.arduino.cc/hc/en-us/articles/4733418441116-Upload-a-sketch-in-Arduino-IDE)
### Raspberry PI
1.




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
