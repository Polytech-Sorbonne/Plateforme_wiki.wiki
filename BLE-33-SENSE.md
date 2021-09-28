[Home](https://store.arduino.cc/products/arduino-nano-33-ble-sense)   
[GettingStarted](https://www.arduino.cc/en/Guide/NANO33BLESense)

# Astuces

1. Pour utiliser le port série en communication il faut réaliser une manip car lors de la programmation de la carte le port est changé. 
Il faut donc le revalidé dans outils/Port pour pouvoir utiliser le moniteur série dans Arduino IDE.

2. Pour utiliser les pins RX et TX avec une carte extérieur (type Wizol) il faut utiliser l'objet SERIAL1 a la place de SERIAL (qui lui vas vers l'USB)