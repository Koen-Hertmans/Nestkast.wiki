Omdat de kans groot is dat de nestkast zich op een locatie bevindt waar geen wifi verbinding zal zijn gaan we zelf een wifi netwerk uitzenden. Om de bestanden te kunnen downloaden zal men dus met een laptop of dergelijke zich in de buurt van de nestkast moeten bevinden.

### Installatie
Installeer de hostapd module

`$ sudo apt install hostapd`

start de acces point service bij opstarten

`$ sudo systemctl unmask hostapd`
`$ sudo systemctl enable hostapd`

Voor DNS en DHCP moet de dnsmasq package geïnstalleerd worden 

`$ sudo apt install dnsmasq`

Nu gaan we de wireless interface een static ip adres geven.
Open de dhcpcd.conf file

`$ sudo nano /etc/dhcpcd.conf`

Ga naar het einde van het bestand en plak de volgende lijnen

`interface wlan0`\
    `static ip_address=192.168.4.1/24`\
    `nohook wpa_supplicant`

[Voorbeeld](https://github.com/Koen-Hertmans/Nestkast/blob/main/Files/Config/dhcpcd.conf)

Om zeker te zijn dat wifi niet geblokkeerd is doe het volgende

`$  sudo rfkill unblock wlan`

Configureer de DHCP en DNS 

`$ sudo nano /etc/dnsmasq.conf`

Voeg het volgende toe

`interface=wlan0 # Listening interface` \
`dhcp-range=192.168.4.2,192.168.4.20,255.255.255.0,24h`\
`                # Pool of IP addresses served via DHCP`\
`domain=wlan     # Local wireless DNS domain`\
`address=/vogelkast.local/192.168.4.1`\
                `# Alias for this router`\

[Voorbeeld](https://github.com/Koen-Hertmans/Nestkast/blob/main/Files/Config/dnsmasq.conf)

Bij adrress kan je de hostname van je website bepalen momenteel staat dit op vogelkast.local om ervoor te zorgen dat owncloud het domein vertrouwd moet de hostnaam bij trusted domains toegevoegd worden in de config.php file. Hierin plaats je best ook het ip adres van je raspberry pi.

` array (`\
`0 => 'vogelkast.local',`\
`1 => '192.168.4.1',`\
`),`\

[Voorbeeld](https://github.com/Koen-Hertmans/Nestkast/blob/main/Files/Config/config.php)

Maak een hostapd config file aan en voeg het volgende toe

`$ sudo nano /etc/hostapd/hostapd.conf`

`country_code=BE`\
`interface=wlan0`\
`ssid=Gateway-Nestkast`\
`hw_mode=g`\
`channel=7`
`macaddr_acl=0`\
`auth_algs=1`\
`ignore_broadcast_ssid=0`\
`wpa=2`\
`wpa_passphrase=AardvarkBadgerHedgehog`\
`wpa_key_mgmt=WPA-PSK`\
`wpa_pairwise=TKIP`\
`rsn_pairwise=CCMP`

[Voorbeeld](https://github.com/Koen-Hertmans/Nestkast/blob/main/Files/Config/hostapd.conf)

Bij ssid kan de naam van je accespoint bepaald worden, bij hw_mode kan de frequentie van het signaal bepaald worden.

Mogelijkheden:
* a = IEEE 802.11a (5 GHz)
* b = IEEE 802.11b (2.4 GHz)
* g = IEEE 802.11g (2.4 GHz)
* ad = IEEE 802.11ad (60 GHz)

Doe een reboot en de accespoint zou gemaakt moeten zijn.

`$ sudo reboot`

[Back to Home](https://github.com/Koen-Hertmans/Nestkast/wiki)