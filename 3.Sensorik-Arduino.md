## Arduino 
Arduino (in Europa auch als Genuino bekannt), ist eine Physical-Computing Plattform mit Analogen und Digtalen Ein- und Ausgängen. Somit ist sie sehr gut dafür geeignet verschiedene Sensoren anzuschließen und deren Werte zu verarbeiten.

Auf der Softwareseite bietet Arduino eine eigene Entwicklungsumgebung, welche extra für die Arduino Plattform entwickelt wurde und möglichst Benutzerfreundlich gestaltet wurde.
Die Programmierung erfolgt in einer C/C++ ähnlichen Programmiersprache, bei welcher technische Details wie die Header Dateien ausgeblendet werden.

Mittlerweile gibt es eine breite Community die verschiedeneste Projekte im Netz online stellt. Dies erleichtert den Einstieg in die Sensorprogrammierung zusätzlich.

## Grove Plattform
Grove bietet eine Sensor Plattform welche für verschiedene Mikrokontrollersysteme ausgelegt wurde. Darunter befindet sich auch die Arduino Plattform. Mittels eines sogenannten Shields lässt sich die Arduino Plattform um die Grove Plattform erweitern. Das Grove Shield bietet eine Community basierte Dokumentation zu den einzelnen Modulen. Auf der Webseite http://wiki.seeed.cc finden sich Anleitungen zu allen verfügbaren Grove-Modulen. 

## Sensor Plattform Deppresions App
Für unser Projekt sollen verschiedene Umgebungsparameter gemessen werden, diese per Android App dem Nutzer mittteilen und gebenenfalls die Umgebung anpassen. Hierfür wird ein Air-Quality Sensor v1.3 und ein Digital Light Sensor genutzt, welche auf der Grove Plattform basieren. Zusätzlich wird der Temperatur Sensor (TMP36) genutzt, welcher nicht direkt auf der Grove Plattform basiert und direkt an die Ein/Ausgänge des Arduino Boards angeschlossen werden muss.
