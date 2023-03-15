# Raspberry pi EEE / Priority
Vi har oplevet at Pi'en har mistet forbindelsen på det kablet netværk til switch og plc. Her har vi derfor slået Energy-Efficient Ethernet fra, da vi efter fejlsøgning kom frem til, at dette kunne skabe problemer.
for at slå EEE fra på Pi'en har vi brugt denne commando. Der er en chance for at EEE bliver slået til ved reboot af Pi'en.
~~~
ethtool --set-eee eth0 eee off
~~~

# Arduino not connected to master
reset arduino og/eller re-upload koden til arduinoen.