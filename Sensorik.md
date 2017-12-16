## Inhaltsverzeichnis
[3.1 Vitaldaten-Sensorik, Umgebungssensorik](#Vitaldaten)

[3.2 Interfaces](#Interfaces)

[3.3 Sicherheit und Datenschutz](#Sicherheit)

[3.4 Machine Learning oder mobile App Analytics](#Machine)


## <a name="Vitaldaten"></a> 3.1 Vitaldaten-Sensorik, Umgebungssensorik
Samsung Android SDK

- Erlaubt Datenaustausch zwischen Partner-App (eigeger App) und Samsung Health


![process](process.jpg)
 

- Samsung Health Android SDK - Data API Reference
Dokumentation:
http://img-developer.samsung.com/onlinedocs/health/android/data/index.html

- Health Data Framework:
    *Health Data Store
        **Handling the connection to Samsung Health.
        **Inserting, reading, updating, deleting health data.
        **Based on unified units. See API Reference’s descriptions for each data type.

    *Health Data Type
        **Platform-defined and custom data type.
	

- Samsung Health Service
Programming Guide und Dokumentation:
https://devicebase.net/products/638/samsung-s-health-app-programming-guide.pdf

## <a name="Interfaces"></a> 3.2 Interfaces: z.B. VR, Sprachsteuerung, Pencil, Touch, Gesten

### Fragebogen Depressionstest
![WHO](WHO.png)



## <a name="Sicherheit"></a> 3.3 Sicherheit und Datenschutz
### Alexa
- Nutzung der Mikrofone: Die Leuchte signalisiert, ob sie eingeschaltet sind oder aufzeichnen
- blau: wenn sie gerade ein Kommando entgegennimmt  
- rot: wenn sie jemand mit einem Knopfdruck ausschaltet (Mikrofone auch vom Strom getrennt)
- Alle Anfragen werden aufgezeichnet, sind aber in der App löschbar
- Aufzeichnen von Sekundenabschnitten im Gerät um auf das Schlüsselwort(Alexa) zu hören
- Es werden einige Sekunden vor und nach dem Schlüsselwort und Kommando mit zu den Servern gesendet

### Samsung Gear Fit2

Erfasst, gespeichert und bearbeitet werden personenbezogene, sensible Daten.

Nach deutschem Datenschutzrecht zählen Gesundheitsdaten zu den personenbezogenen Daten (§ 3 BDSG), welche nur durch eine andere spezielle Reglung oder die Zustimmung des Betroffenen erhoben, verarbeitet und genutzt werden können (§ 4 BDSG). Gesundheitsdaten werden als äußerst sensibel eingestuft, weil diese den Gesundheitszustand und die Gewohnheiten des Betroffenen betreffen (z.B. Raucher oder Nichtraucher, Ernährungsgewohnheiten). Aus diesem Grund sind diese neben dem Bundesdatenschutzgesetz auch durch spezielle Regelungen geschützt:

- E-Health Gesetz (Gesetz über sichere Digitale Kommunikation im Gesundheitswesen)
- IT-Sicherheitsgesetz
- Ab 2018 gilt natürlich auch die Europäische Datenschutz-Grundverordnung (DS-GVO)
- Bundesdatenschutzgesetz (BDSG)

Nach § 9 BDSG ist die verantwortliche Stelle (App-Hersteller) dazu verpflichtet, entsprechende Maßnahmen zu treffen, die die Sicherheit der Daten gewährleisten. Diese werden bei sensiblen Daten, wie Gesundheitsdaten, einem besonders hohen Maßstab unterliegen. Nach §§ 43, 44 BDSG sind unrechtmäßige Datenverarbeitungen nach BDSG zu sanktionieren.   Mit der Datenschutz-Grundverordnung steigen die Sanktionen für Verstöße gegen Datenschutz.
Quelle: https://brands-consulting.eu/externer-datenschutzbeauftragter-datenschutz-bei-medizin-und-gesundheits-apps#Rechtsgrundlagen 

- Datenzugriff und weitere Datenverarbeitung erfolgen nur über die entsprechende Bestimmung durch den Benutzer:
![Permission](Permission.jpg)


## <a name="Vitaldaten"></a> 3.4 Machine Learning oder mobile App Analytics

### Alexa
- Alexa wird durch Deep Learning-Funktionen mit Natural Language Understanding und Automated Speech Recognition gesteuert
- Natural Language Understanding ist ein Teil von Natural Language Processing
- Automated Speech Recognition ist die Übersetzung von Sprache zu Text
