Bisher habe ich hier nur Experimente mit Wireshark gemacht. Diese müssten mal komplementiert werden und auch in Code übernommen werden.

Was die Software macht um die PDU zu finden, sie sendet von UDP-Port 51230 an Broadcast (255.255.255.255) Port 51230 die Nachricht (in Hex):  
`a7 40 02 00 e9`  
das ist wohl eine Art Ping.

Das letzte Byte ist immer eine Prüfziffer einfach alle Bytes addieren.

Die PDU antwortet dann mit verschiedenen Infos (die sich auch relativ leicht entschlüsseln lassen). Dies sind die Konfiguration, eine Versionsinfo, die Namen der Sockets und Status der Schalter.

Die Antworten beginnen immer mit  
`a7 42 <Byte Art der Antwort> <Byte Länge der Nutzdaten> <Nutzdaten> <Prüfziffer>`

Die Antwort zum Portstatus ist:  
* Port 1,2,6,7,8 an:  
`a7 42 06 08 e2 00 00 04 26 1f e3 05`  
`a7 42 06 <Länge 08> e2=226V 00 00 04=0.4A 26=38°C (Serverschrank) 1f=31% Luftfeuchte e3=Port 1110 0011`

* Port 1,2,3,4,5,6,7,8 an:  
`a7 42 06 08 e2 00 00 04 26 1f ff 05`  
`a7 42 06 <Länge: 08> e2=226V 00 00 04=0.4A 26=38°C (Serverschrank) 1f=31% Luftfeuchte e3=Port 1111 1111`

Die Steuerung erfolgt dann mit einer 7 Byte Nachricht direkt an die IP der PDU und Port 51230, z.B.

* `a7 41 0c 02 01 04 fb`  
`= a7 41 0c <Länge 02> 01=Einschalten 04=Binär 0000 0100=Port 3 <Prüfziffer fb>`
* `a7 41 0c 02 01 08 ff`  
`= a7 41 0c <Länge 02> 01=Einschalten 08=Binär 0000 1000=Port 4 <Prüfziffer fb>`
* `a7 41 0c 02 01 10 07`  
`= a7 41 0c <Länge 02> 01=Einschalten 10=Binär 0001 0000 Port 5 <Prüfziffer 07>`
* `a7 41 0c 02 02 10 08`  
`= a7 41 0c <Länge 02> 02=Ausschalten 10=Port 5 <Prüfziffer 08>`
* `a7 41 0c 02 02 08 00`  
`=a7 41 0c <Länge 02> 02=Ausschalten 08=Port 4 <Prüfziffer 00>`
* `a7 41 0c 02 02 04 fc`  
`=a7 41 0c <Länge 02> 02=Ausschalten 04=Port 3 <Prüfziffer fc>`