## Inhaltsverzeichnis
[2.1 Anforderungen (priorisierte, bewertete User Stories, Abnahmekriterium)](#Anforderungen)

[2.2 Risikobetrachtung aus Anwendersicht](#Risikobetrachtung)

[2.3 Systemüberblick: Komponenten, Architektur, Software-Code-Design](#Systemüberblick)

[2.4 Technologie: Funktionsfähigkeit der Komponenten, „Hello-World“](#Technologie)

## <a name="Anforderungen"></a> 2.1 Anforderungen (priorisierte, bewertete User Stories, Abnahmekriterium)

| Story ID | Als ... | will ich ...                             | um ...                                   | Story Points | Prio | Abnahmekriterien                         | Status            |
| -------- | ------- | ---------------------------------------- | ---------------------------------------- | ------------ | ---- | ---------------------------------------- | ----------------- |
| 1        | Nutzer  | mich anmelden können                     | die Anwendung nutzen zu können           | 5            | 1    | Ich kann mich bei einer Anmeldemaske einloggen | nicht verifiziert |
| 2        | Nutzer  | meine Stimmung dokumentieren             | meinen Gesamtzustand verfolgen zu können | 13           | 1    | Es gibt eine Visualisierung meiner Daten. | nicht verifiziert |
| 3        | Nutzer  | meine Vitaldaten dokumentieren           | meinen Gesundheitszustand verfolgen zu können | 20           | 1    | Es gibt eine Visualisierung meiner Daten. | nicht verifiziert |
| 4        | Nutzer  | vorhandene Geräte für die App nutzen     | nicht neue Geräte anschaffen zu müssen   | 40           | 5    | Es können eine Philips Hue, eine Samsung Smart Gear und ein Arduino verwendet werden. | nicht verifiziert |
| 5        | Nutzer  | eigene Playlists anlegen                 | meinem Geschmack entsprechende Musik gespielt zu bekommen | 13           | 4    | Mir wird zu meinem Geschmack passende Musik vorgespielt. | nicht verifiziert |
| 6        | Nutzer  | mein System per Plug&Play initialisieren können | möglichst wenig Installationsaufwand zu haben | 40           | 5    | Die Installation/Initialisierung der Gerät ist einfach und in weniger als 10 Minuten zu erledigen. | nicht verifiziert |
| 7        | Nutzer  | in der passenden Schlafphase geweckt werden | ausgeschlafen in den Tag starten zu können | 20           | 1    | Der Wecker klingelt in einer Leichtschlafphase. | nicht verifiziert |
| 8        | Nutzer  | immer die passende Beleuchtung in meinem Raum haben | mich zuhause wohl zu fühlen              | 13           | 1    | Die Phillips Hue Leuchte passt sich meiner Stimmung an. | nicht verifiziert |
| 9        | Nutzer  | unerwünschte Funktionen deaktivieren können | das System an meine Bedürfnisse/Wünsche anpassen zu können | 8            | 5    | Ich kann nervige Push-Notifications deaktivieren. | nicht verifiziert |
| 10       | Nutzer  | dass sich das System in meinen Alltag integriert | möglichst wenig Mehraufwand durch die Nutzung zu haben | 20           | 1    | Mein Tagesablauf wird nicht schwerwiegend gestört. | nicht verifiziert |

## <a name="Risikobetrachtung"></a> 2.2 Risikobetrachtung aus Anwendersicht
![Risiko](risiko.png)

## <a name="Systemüberblick"></a> 2.3 Systemüberblick: Komponenten, Architektur, Software-Code-Design

#### Alexa Entwicklung
<img src="AlexaechoDot.jpg" width="300" height="300">

Alexa ist der cloudbasierte Sprachdienst von Amazon, verfügbar für uns über den Amazon Echo Dot (2. Generation). Mit Alexa können wir ein natürliches Spracherlebnisse für die Kunden entwickeln und ihnen eine Unterstützung für ihr Heim ermöglichen. Die Nutzer können einen Depressionstest mit Alexa machen um sich Rückmeldung zu ihrem Zustand und einer möglichen Depression zu bekommen. Sollte eine mögliche Depression bestehen weißt Alexa darauf hin sich professionelle Hilfe zu suchen.

Alexa ist ein Sprachservice, der auf Geräten, wie dem Echo Dot verfügbar ist. Alexa bietet Nutzern über Skills Zugang zu vielen Anwendungen. In unserem Fall wird der Skill "Meine Stimmung" entwickelt, welche mit dem Nutzer einen Depressionstest durchführt. Die Ergebnisse werden in der DynamoDB von AWS Amazon gespeichert. Für den Kunden wird ein Mittelwert über alle Antworten gebildet, die der Kunde über Wochen gegeben hat. Je länger der Nutzer den Skill verwendet, desto besser ist die Aussagekraft des Ergebnisses.

Eine Übersicht über die Entwicklung für das Alexa Skills Kit ist hier zu finden: [Alexa Skills Kit in Deutschland](https://developer.amazon.com/de/alexa-skills-kit)

Die Dokumentation zum Entwickeln für das Alexa Skills Kit ist hier zu finden: [Alexa Skills Kit](https://developer.amazon.com/de/docs/ask-overviews/build-skills-with-the-alexa-skills-kit.html)

Der Amazon Echo Dot kann zusätzlich auch als Bluetooth Speaker verwendet werden.

Amazon Echo Dot ist auf amazon.de verfügbar: [Echo Dot (2. Generation)](https://www.amazon.de/Amazon-Echo-Dot-Generation-Wei%C3%9F/dp/B01DFKC22A/ref=sr_1_1?ie=UTF8&qid=1516016638&sr=8-1&keywords=echo+dot)



#### Planung der User Interaktion mit Alexa

* User:  Alexa, öffne meine Stimmung.  
* Alexa: Hallo! Schön dass du da bist! Willst du mit deinem Stimmungstest beginnen?  
* User:  Ja
* Alexa: OK. Ich stelle dir nun 5 Fragen zu deiner heutigen Stimmung. Wie häufig warst du heute froh und guter Laune?  
* User:  Immer wieder.  
* Alexa: Ok. Wie häufig hast du dich heute ruhig und entspannt gefühlt?  
* User:  Mehr als den halben Tag.
* Alexa: Wie häufig hast du dich heute energisch und aktiv gefühlt?  
* User:  Zu keinem Zeitpunkt.  
* Alexa: Ok. Wie häufig hast du dich frisch und ausgeruht gefühlt?  
* User:  Manchmal.  
* Alexa: Wie häufig hast du dich heute für Dinge interessiert?  
* User:  Fast immer.  
* Alexa: Ok. Dein Ergebnis spricht für ein gutes Wohlbefinden. Danke für deine Zeit! Schau morgen wieder vorbei!  

### Samsung Gear Fit 2
- Smartwatch, die viele praktische Eigenschaften in einem kompakten Gerät vereint. Integrierter Schrittzähler, Puls-, Distanz- und Geschwindigkeitsmesser, optische Herzfrequenzmessung.
  ![Samsung Gear Fit 2](gear.jpg)
### Samsung Health
- Samsung Health bietet Kernfunktionen, damit Ihr Körper fit bleibt. Ihre täglichen Aktivitäten und Gewohnheiten werden für eine erfolgreiche Ernährung und einen fitten Lebenssiel aufgenommen und analysiert.
### Samsung Health SDK
- Zugriff auf die S Health Daten http://developer.samsung.com/health
  ![Datenzugriff](Android_SDK.jpg)
### Philips Hue

Die Philips Hue ist ein smartes Lichtsystem, welches zentral über eine App gesteuert werden kann. Zusätzlich wird für dieses System unterschiedliche Typen von Lampen bzw. Leuchtmittel angeboten. Die LED-Birnen können hierbei mit jeder beliebigen Lampe (E27 und E14 Fassung) verwendet werden. Es wird zwischen drei Arten von LED Birnen unterschieden [[1]]:

* *Hue White* : Die Hue White Lampe hat ein warmweißes Licht, welches sich dimmbar ist.
* *Hue White Ambience*:  Die Hue White Ambience Lampe ist ebenfalls dimmbar, deckt jedoch ein größeres Lichtsepktrum ab. So kann die Lichttemperatur der Lampe von Warmweiß bis Tageslichtweiß stufenlos eingestellt werden.
* *Hue White and color ambience*: Die Hue White and color ambience bietet zusätzlich noch 16 Millionen Farben an sowie verschiedenen Funktionen, wie eine automatische Lichtsteuerung durch Musik. 

Neben den unterschiedlichen Leuchtmitteln setzt Philips auf eine volle Integration des Lichtsystems in eine Smart Home Umgebung. So besteht die Möglichkeit die Hue Lampen für Amazons Alexa zu steuern oder in das Apple Homekit zu integrieren. [[2]]

Im Rahmen dieses Projektes wurde sich dazu entschieden, Hue White Ambience Lampen zu nehmen. Durch die unterschiedlichen Lichttemperaturen kann die Stimmung einer Person direkt und aktiv beeinflusst werden. Zusätzlich kombiniert die Lampe durch das Lichtspektrum verschiedene Funktionen, welche nützlich für die Stimmung einer Person sind. So kann die Hue White Ambience Lampe beispielsweise als Unterstützung für den Start in den Tag durch die Sonnenaufgangsfunktion genutzt werden. [[3]]

![Übersicht der genutzten Produkte (von links nach rechts): Hue Bridge, 2x Hue White Ambienence Lampe, Hue Fernbedinung [[4]]](philipshue.png)
*Übersicht der genutzten Produkte (von links nach rechts): Hue Bridge, 2x Hue White Ambienence Lampe, Hue Fernbedinung [[4]]*

Für die Steuerung der Lampen bietet Philips eine App an. Zustzälich gibt es eine Fernbedienung, welche grundlegende Funktionen wie Dimmen, An, Aus und das Wechseln zwischen Szenen erlaubt. Szenen sind hierbei vordefinierte Lichtstimmungen, welche durch Philips festgelegt wurden. Die Fernbedienung dient zusätzlich als Ersatz für einen Lichtschalter und bringt aus diesem Grund auch eine magnetische Wandhalterung mit sich. Über die App können die Lampen manuell oder über die Szenen gesteuert werden. Zusätzlich wird die Möglichkeit verschiedene Timer einzustellen, beispielsweise für das Einschlafen oder Aufwachen.

Darüber hinaus bietet Philips eine API zur Steuerung der Lampen [[5]] und einen passenden Android SDK hierfür an. In unserem Produkt können die vorhandenen Lampen manuell gesteuert werden. Zusätzlich gibt es eine automatische Steuerung der Lampen. Bei der automatischen Steuerung werden auf Basis von Lichthelligkeits- und Lichttemperaturmessenwerten die Lampen auf die perfekte Lichteinstellung eingestellt. Die Messerwerte werden durch ein Arduino Modul erhoben. 

[1]: https://www2.meethue.com/de-de/produkte.starter-kits	"Hue Produkte (letzter Zugriff: 28.01.2018)"
[2]: https://www2.meethue.com/de-de/friends-of-hue	"Friends of Hue (letzter Zugriff: 28.01.2018)"
[3]: https://www2.meethue.com/de-de/p/hue-white-ambiance-doppelpack-e27/8718696729083	"Hue White ambiance (letzter Zugriff: 28.01.2018)"
[4]: https://www.stuff.tv/philips/hue/review	"Philips Hue review (letzter Zugriff: 28.01.2018)"
[5]: https://www.developers.meethue.com/philips-hue-api	"Philips hue api (letzter Zugriff: 28.01.2018)"

### Quellen:
* [[1]] [Hue Produkte (letzter Zugriff: 28.01.2018)](https://www2.meethue.com/de-de/produkte.starter-kits)
* [[2]] [Friends of Hue (letzter Zugriff: 28.01.2018)](https://www2.meethue.com/de-de/friends-of-hue)
* [[3]] [Hue White ambiance (letzter Zugriff: 28.01.2018)](https://www2.meethue.com/de-de/p/hue-white-ambiance-doppelpack-e27/8718696729083)
* [[4]] [Philips Hue review (letzter Zugriff: 28.01.2018)](https://www.stuff.tv/philips/hue/review)
* [[5]] [Philips hue api (letzter Zugriff: 28.01.2018)](https://www.developers.meethue.com/philips-hue-api)

## <a name="Technologie"></a> 2.4 Technologie: Funktionsfähigkeit der Komponenten, „Hello-World“

### Alexa Skill Hallo Welt
Entwicklung einer Hello-World Anwendung für Alexa
#### Entwicklung eines Interaction Models für den Alexa Skill
![Alexa Interaction Model](AlexaInteractionModel.png)

#### Entwicklung einer Lambda Funktion in der AWS Management Console
![Alexa Lambda](AlexaLambda.png)

#### Testen der Hallo Welt Anwendung über den Simulator
![AlexaSimulator](AlexaSimulator.png)



### Samsung Gear Fit 2
- Endgerät - Samsung Galaxy S6
- Android Version - 6.0, Marshmallow, API 23
- App - Schrittzähler
- Datenquelle - Samsung Health
- Sensor - Fitnesstracker, Samsung Gear Fit 2
- Ergebnisse:  

![Schrittzähler](S_Health.jpg)
