Er worden 2 python programma gerund. Het ene programma gebruikt de infrarood sensor en de camera om als er beweging is in de nestkast de video opname te starten en deze op te slaan in de owncloud. Het andere zal met de DHT11 de temperatuur meten en dit in een bestand zetten dat ook op de owncloud staat.
### Video
[Link naar python script](https://github.com/Koen-Hertmans/Nestkast/blob/main/Files/Python/video.py)

In het python script wordt zit een oneindig while loop waarin gekeken wordt als de sensor beweging detecteert de camera gestart wordt. Een teller wordt gestart die elke seconde telt en zolang de sensor beweging ziet blijft de camera filmen. Als de beweging stopt of de teller bereikt 300s /5 min dan stopt de camera en wordt het bestand opgeslagen. Voor elk bestand wordt een string aangemaakt met de datum en het tijdstip in zodat elk bestand een unieke naam heeft. Zie ook dat camera enabled is in de raspi-config. Het script kan gerund worden met 

`$ python video.py`
### Temperatuur
[Link naar python script](https://github.com/Koen-Hertmans/Nestkast/blob/main/Files/Python/temp.py)

Om de DHT11 te gebruiken moet eerst de Adafruit_dht module geïnstalleerd worden met
 
`$ sudo pip3 install Adafruit_DHT`

In het script zit ook een oneindige while loop waar de dht sensoren worden uitgelezen en hun waardes worden in een bestand geplaatst dit gebeurt elke 5min maar kan worden aangepast door de time.sleep waarde te veranderen.
het script moet gerund worden met python3 i.p.v. gewoon python anders krijg je een error dat de dht module niet gevonden kan worden.

`$ python3 temp.py`

### Run bij Opstart

Om de python scripts te runnen bij het starten gaan we lijnen toevoegen aan het .bashrc script dat wordt uitgevoerd bij het opstarten van de Raspberry Pi. Het .bashrc script bevindt zich in de home folder. We gaan ook in dit script ervoor zorgen dat de USB gemount is.

`$ cd`
`$ nano .bashrc `

Voeg de volgende lijnen op het einde van het bestand.

`sudo mount /dev/sda1 /mnt/USBdrive`\

`if ps -al | grep "python$" ; then`\
	`echo "Already running"`\
`else`\
	`python /home/pi/DOC/video.py &`\
`fi`\
`if ps -al | grep "python3" ; then`\
        `echo "Already running"`\
`else`\
	`python3 /home/pi/DOC/temp.py &`\
`fi`\

[Voorbeeld](https://github.com/Koen-Hertmans/Nestkast/blob/main/Files/Script/.bashrc)

Omdat dit script ook wordt uitgevoerd bij een ssh verbinding kijken we eerst of de python scripts al aan het draaien zijn. We starten de scripts ook in de achtergrond zodat we met een ssh nog andere aanpassingen kunnen doen zonder de scripts te moeten stoppen.

[Back to Home](https://github.com/Koen-Hertmans/Nestkast/wiki)  