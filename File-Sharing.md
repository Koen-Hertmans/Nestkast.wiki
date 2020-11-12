``Owncloud is een open-source filesharing software zoals dropbox,onedrive. Via de duidelijke web interface is het makkelijk om de bestanden te bekijken en te downloaden. 
### Owncloud Installatie

Eerst moet apache2 geïnstalleerd worden.

`$ sudo apt-get installapache2`

Installeer ook de nodige php modules voor owncloud met apt-get install

Required:

* php5 (>= 5.4)
* PHP module ctype
* PHP module dom
* PHP module GD
* PHP module iconv
* PHP module JSON
* PHP module libxml
* PHP module mb multibyte
* PHP module posix
* PHP module SimpleXML
* PHP module XMLWriter
* PHP module zip
* PHP module zlib

Herstart apache na het installeren van de modules

`$ sudo service apache2 restart`

Haal de nodige bestanden van de owncloud website met

`$ sudo wget https://download.owncloud.org/community/owncloud-latest.tar.bz2`

Pak deze map uit met 

`$ sudo tar -xvf owncloud-latest.tar.bz2`

Verplaatst de uitgepakte owncloud folder naar /var/www/html

`$ mv owncloud /var/www/html`

Verander de eigenaar van deze map met chown

`$ sudo chown _R www-data:www /var/www/html`

Ook moet een database aangemaakt worden voor het gebruik van owncloud. Installeer mysql met.

`$ sudo apt install mariadb-server`

Open mysql

`$ mysql -u root -p`

Maak een nieuwe user aan

`$ CREATE USER 'newuser'@'localhost' IDENTIFIED BY 'password';`

Maak een database

`$ CREATE DATABASE `database_name`;`

Geef de aangemaakte user rechten op deze database

`$ GRANT ALL PRIVILEGES ON database_name.* TO 'newuser'@'localhost';`
`$ FLUSH PRIVILEGES;`

Als de database is aangemaakt en we gaan surfen naar het ip adres van de raspberry pi zouden we dit scherm moeten zien.

![](https://i1.wp.com/learn.pi-supply.com/wp-content/uploads/2016/09/Screen-Shot-2016-09-03-at-18.00.12.png?w=1000&ssl=1)

Hierin moet de naam van de datebase komen en de aangemaakte user. Ook kan een owncloud gebruiker aangemaakt worden op deze pagina. Na het juist invullen van de gegevens zou men in de web interface moeten geraken.

![](https://i1.wp.com/learn.pi-supply.com/wp-content/uploads/2016/09/Screen-Shot-2016-09-04-at-00.04.36.png?w=1000&ssl=1)

### Externe opslag
Om de data van een USB-stick te tonen in de owncloud moeten we een externe opslag linken. Om dit te instellen gaan we in de web interface naar admin en daarna storage.

![](https://doc.owncloud.com/server/10.3/admin_manual/_images/configuration/files/external_storage/local.png)

Vul de naam in bij folder name en in configuration de locatie van de USB.
Als externe opslag niet kan aangeduid worden moet men in de configuratie file van owncloud deze lijn toevoegen.

`'files_external_allow_create_new_local' => 'true',`

[Zie voorbeeld](https://github.com/Koen-Hertmans/Nestkast/blob/main/Files/Config/config.php)

[Back to Home](https://github.com/Koen-Hertmans/Nestkast/wiki)


