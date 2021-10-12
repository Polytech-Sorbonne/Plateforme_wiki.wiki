[Home](https://store.arduino.cc/products/arduino-nano-33-ble-sense)   
[GettingStarted](https://www.arduino.cc/en/Guide/NANO33BLESense)   
[Pinout-NANOsense_latest.pdf](https://github.com/Polytech-Sorbonne/Plateforme_wiki/blob/master/Pinout-NANOsense_latest.pdf)   

# Astuces

1. Pour utiliser le port série en communication il faut réaliser une manip car lors de la programmation de la carte le port est changé. 
Il faut donc le revalidé dans outils/Port pour pouvoir utiliser le moniteur série dans Arduino IDE.

2. Pour utiliser les pins RX et TX avec une carte extérieur (type Wizol) il faut utiliser l'objet SERIAL1 a la place de SERIAL (qui lui vas vers l'USB)

3. Exemple d'appli sur téléphone, installer la librairie Arduino_ScienceJournal dans Arduino IDE. Puis l'appli arduino science journal sur le playstore. Televersé le programme Nano33BLESenseFirmware. Lancé l'appli avec le bluetooth et choisir capteur et choisir l'arduino détecter dans les paramètres

4. Pour le capteur DS18B20 il faut installer la librairie MaximWire et choisir l'exemple DiscoveryDevices (modifier le port par celui ou vous avez connecter le capteur)