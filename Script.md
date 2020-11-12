I.p.v. van de installatie manueel uit te voeren kan een script gerund worden dat automatisch alles configureert. Na het uitvoeren van het script moet alleen het owncloud account aangemaakt worden en de database gelinkt worden.
### Script
[Link naar startupscript](https://github.com/Koen-Hertmans/Nestkast/blob/main/Files/Script/startupscript.sh)

Voor het script kan worden uitgevoerd moet men de bestanden op de raspberry zetten. Controleer dat de map met bestanden in de home folder staat anders gaat het script de bestanden niet vinden.

`$ cd`\
`$ git clone https://github.com/Koen-Hertmans/Nestkast.git`\
`$ cd Nestkast/Files/Script/`\
`$ sh startupscript.sh`\

Het script gaat eerst controleren of alle modules geïnstalleerd zijn en de ontbrekende installeren dit kan even duren, zorg ervoor dat de Raspberry Pi internet verbinding heeft. er wordt een user pi met wachtwoord rootroot aangemaakt voor mysql en een database genaamd VOGEL. Na het uitvoeren van het script moet owncloud geconfigureerd worden zoals beschreven in de pagina File-Sharing.

[Back to Home](https://github.com/Koen-Hertmans/Nestkast/wiki)