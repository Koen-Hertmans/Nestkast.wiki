### Lijst van onderdelen
* Raspberry pi4
* Camera module
* Pi infrarood sensor
* DHT11 temperatuur sensor
### Raspberry Pi 4
![](https://upload.wikimedia.org/wikipedia/commons/thumb/f/f1/Raspberry_Pi_4_Model_B_-_Side.jpg/300px-Raspberry_Pi_4_Model_B_-_Side.jpg)

De Raspberry Pi is een single board computer die vanwege zijn klein formaat en redelijk goedkope prijs voor projectjes zoals dit.
In 2019 werd de 4e generatie uitgebracht op basis van een quadcore met Cortex A72-cores met een kloksnelheid van 1,5GHz. Deze is volgens de makers drie keer zo krachtig als zijn voorganger, en bevat onder andere usb 3.0, wifi-ac en Gigabit Ethernet. De Raspberry is er in versies met 1GB, 2GB en 4GB RAM.
### Camera module
![](https://www.raspberrypi.org/homepage-9df4b/static/621b26de7977c5b8d765b3003b341a49/ae23f/68fe7e4cb53767ad6c033bf3b46da3452188a24a_pi-camera-front-1-1426x1080.jpg)

De Raspberry Pi Camera v2 heeft een 8 megapixel Sony IMX219 beeldsensor en is verbonden aan de Raspberry Pi via Camera Serial Interface (CSI). De camera kan foto's nemen met een resolutie van 3280 x 2464 pixels en video's van 1080p30, 720p60 en 640x480p60/90 resolutie.
### Pi infrarood sensor
![](https://cdn-learn.adafruit.com/guides/cropped_images/000/000/030/medium640/proximity_pirsensor.jpg?1520539813)
 
De PIR (passive infrared sensor) detecteert beweging via infrarood signalen. We noemen het een passieve sensor omdat het zelf geen signaal uitzendt om beweging te detecteren, maar de infrarood signalen van de kamer bekijkt en wacht op een verandering hierin.
![](https://cdn-learn.adafruit.com/assets/assets/000/013/829/large1024/proximity_PIRbackLabeled.jpg?1390935476)

De sensor heeft 2 oranje potentiemeters waarmee de sensitiviteit en de detectie tijd geregeld kunnen worden. Ok zijn er 2 modes repeatable en non-repeatable. Bij repeatable gaat de sensor naar hoog bij beweging en weer naar laag wanneer de tijd verlopen is die geregeld wordt door de potentiemeter. Bij non-repeatable gaat de sensor naar hoog bij beweging en pas laag als er geen beweging meer is. Deze modus gaan we gebruiken voor ons project. De retrigger setting jumper bepaald de modus op de foto staat hij momenteel in repeatable modus dus deze moet veranderd worden.
### DHT11
![](https://www.circuitbasics.com/wp-content/uploads/2015/12/DHT11-Pinout-for-three-pin-and-four-pin-types-2-1024x742.jpg)

De DHT11 is een digitale temperatuur en vochtigheid sensor die werkt op 3-5V. Het gebruikt Single Wire Serial Communication om
data door te sturen waardoor aansluiten zeer makkelijk is.

[Back to Home](https://github.com/Koen-Hertmans/Nestkast/wiki)