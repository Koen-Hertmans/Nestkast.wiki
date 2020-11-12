# Welcome

De bedoeling van dit project is om een nestkast te maken die automatisch video-opnames maakt van de vogel die binnen zit.
De vogelkast gaat zijn eigen netwerk uitzenden via wifi waarmee verbonden kan worden en via een fileserver met web interface kunnen de video's gedownload worden zodat deze bekeken kunnen worden. Ook wordt de temperatuur gemeten van zowel binnenin de nestkast als buiten.

## Onderdelen

* Raspberry pi4
* Camera module
* Pi infrarood sensor
* DHT11 temperatuur sensor

[Link naar sub pagina met informatie over de onderdelen](https://github.com/Koen-Hertmans/Nestkast/wiki/Onderdelen)

## Opbouw
De onderdelen worden verbonden aan de GPIO pins van de Raspberry Pi. De camera module wordt verbonden aan de camera poort op de Raspberry Pi.  

[Link naar shema opbouw](https://github.com/Koen-Hertmans/Nestkast/wiki/Opbouw)

# Installatie
## Het programma
Er worden 2 python programma gerund. Het ene programma gebruikt de infrarood sensor en de camera om als er beweging is in de nestkast de video opname te starten en deze op te slaan in de owncloud. Het andere zal met de DHT11 de temperatuur meten en dit in een bestand zetten dat ook op de owncloud staat.

[Link naar Programma](https://github.com/Koen-Hertmans/Nestkast/wiki/Programma)

## File sharing
Owncloud is een open-source filesharing software zoals dropbox,onedrive. Via de duidelijke web interface is het makkelijk om de bestanden te bekijken en te downloaden.

[link naar File-Sharing](https://github.com/Koen-Hertmans/Nestkast/wiki/File-Sharing)

## Wifi netwerk
Omdat de kans groot is dat de nestkast zich op een locatie bevindt waar geen wifi verbinding zal zijn gaan we zelf een wifi netwerk uitzenden. Om de bestanden te kunnen downloaden zal men dus met een laptop of dergelijke zich in de buurt van de nestkast moeten bevinden.

[Link naar Wifi netwerk](https://github.com/Koen-Hertmans/Nestkast/wiki/Wifi-netwerk)

## Script
I.p.v. van de installatie manueel uit te voeren kan een script gerund worden dat automatisch alles configureert. Na het uitvoeren van het script moet alleen het owncloud account aangemaakt worden en de database gelinkt worden.

[Link naar Script](https://github.com/Koen-Hertmans/Nestkast/wiki/Script)