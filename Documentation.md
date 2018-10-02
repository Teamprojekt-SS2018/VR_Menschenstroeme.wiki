1. [Teammitglieder](#teammitglieder)
2. [Zweck des Projekts](#zweck-des-projekts)
3. [Der Kunde und andere Stakeholder](#der-kunde-und-andere-stakeholder)
4. [Benutzer des Produkts](#benutzer-des-produkts)
5. [Mandat Einschränkungen](#mandat-einschränkungen)
6. [Benennungskonventionen und Definitionen](#benennungskonventionen-und-definitionen)
7. [Relevante Fakten und Annahmen](#relevante-fakten-und-annahmen)
8. [Der Umfang des Werkes](#der-umfang-des-werkes)
9. [Der Umfang des Produkts](#der-umfang-des-produkts)
10. [Funktions- und Datenanforderungen](#funktions--und-datenanforderungen)
    - 10.1 [Projektanforderung](#projektanforderung)
    - 10.2 [Produktanforderung](#produktanforderung)
11. [Look-and-Feel-Anforderungen](#look-and-feel-anforderungen)
12. [Bedienbarkeit und Menschliche Anforderungen](#bedienbarkeit-und-menschliche-anforderungen)
13. [Leistungsanforderungen](#leistungsanforderungen)
14. [Betriebs- und Umweltanforderungen](#betriebs--und-umweltanforderungen)
15. [Anforderungen an die Wartbarkeit und den Support](#anforderungen-an-die-wartbarkeit-und-den-support)
16. [Sicherheitsanforderungen](#sicherheitsanforderungen)
17. [Kulturelle und politische Anforderungen](#kulturelle-und-politische-anforderungen)
18. [Gesetzliche Anforderungen](#gesetzliche-anforderungen)
19. [Offene Fragen](#offene-fragen)
20. [Off-the-Shelf Solutions](#off-the-shelf-solutions)
21. [Neue Probleme](#neue-probleme)
22. [Aufgaben](#aufgaben)
23. [Migration auf das neue Produkt](#migration-auf-das-neue-produkt)
24. [Risiken](#risiken)
25. [Kosten](#kosten)
26. [Benutzerdokumentation und Schulung](#benutzerdokumentation-und-schulung)
    - 25.1 [Spielregeln](#spielregeln)
    - 25.2 [Erklärung der UI](#erklärung-der-ui)
27. [Wartezimmer](#wartezimmer)


# Zweck des Projekts

Dieses Projekt wird im Umfang des Studiums der Htwg-Konstanz als Teamprojekt unter der Beaufsichtigung von Frau Prof. Axthelm,
und Prof. Boger bearbeitet.
In diesem Projekt soll ein von Frau Prof. Axthelm in einer Firma entwickeltes Programm zur Errechnung von Menschenstromdaten in Virutal Reality
visualisiert werden.

# Der Kunde und andere Stakeholder

Dieses Projekt steht ihnen kostenlos zur Verfügung.

Geeignet für jeden der Interesse daran hat Menschenströme in Virutal Reality darzustellen.

Frau Prof. Axthelm ist Stakeholder.

# Benutzer des Produkts

Dieses Produkt richtet sich an alle interessenten von Virtual Reailty sowie Privatpersonen und Firmen die 
Interesse an derder Darstellung von Menschenströmen haben.

# Mandat Einschränkungen

Die Einschränkungen umfasst folgende Punkte:  
	- Benutzung von Virtual Reality  
    - Benutzung von Unity  
    - Benutzerfreundlichkeit  

# Benennungskonventionen und Definitionen

Die Paketstruktur des Projekts könnte zum Beispiel wie Folgt aussehen:

```text
Assets
    |
    |---01_ImportedAssets
    |
    |---02_SceneObjects
    |
    |---03_Scripts
    |
    |---04_Design
	|
	|---05_SaveData
	|
	|---Resources
	|
	|---Simulation.unity
Packages
ProjectSettings
ConfigMuenster.dat
Muensterplatz.am_fmt
VRData.dat
```

Da die zu benutzenden Dateien über das Skirpt Manager im Ordner 03_Scripts eingestellt werden, ist
keine Konvention für die .dat, .am_fmt und .dat Datei nötig.

Jedwede Benennung von Parametern, Variablen und Funktionen sollten in einer gut verständlichen und gut lesbaren Art verfasst werden,
welche eine zusätzliche Erklärung des Quellcode durch einen Kommentar überflüssig machen.

# Der Umfang des Werkes

Dieses Projekt wurde im Zeitraum vom 19. März 2018 bis zum 25. Juli 2018 in einem 4er Team umgesetzt.
Über diesem Zeitraum wurde es ständig weiter entwickelt und verbessert.
Um eine gute Zusammenarbeit zu gewährleisten wurde [Waffelio](https://waffle.io/) verwendet.
Wöchentliche Teambesprechungen sorgten für neue User Storys und Ideen zur Umsetzung des Projektes.

Wöchentlicher Aufwand des Projekts: 8h.

# Der Umfang des Produkts

Folgende Punkte wurden als Zielpunkte für das Endprodukt festgelegt:  
	- Einlesen und darstellen von Triangulationen als Simulation in Virtual Reality  
	- Darstellung von "Personen" auf der Simulation  
	- Darstellung eines Raumes mit Tisch auf dem die Simulation liegt und vom User komplett überblickt werden kann  
	- Design Objekte wie z.B. Häuser oder Bäume als "Dekorationen" auf der Simulation platzieren  
	- Durch "Dekorationen" abgeänderte Simulation abspeichen und laden  
	- Die Möglichkeit sich auf der Simulation in Größe der zuvor erstellten "Personen" zu bewegen  

# Funktions- und Datenanforderungen

**Config.dat**  
Die Config.dat Datei beschreibt die Eintellungen der Simulation. Das Format dieser Config.dat Datei ist fest vorgegeben, daher ist es empfohlen diese
Dateien nicht von Hand zu erstellen, sondern diese sich von Frau Dr. Axthelm generieren und zur Verfügung stellen zu lassen.  
In dieser Config.dat datei wird die Charakteristische Länge der Simulation und damit die Größe der Simulation eingestellt.
Ebenso wird hier die charakteristische Zeit in Sekunden und die Maximale Dichte von Personen pro Quadratmeter Festgelegt.  
In dieser Datei sind außerdem die Anfangsbedingungen, also die Anzahl der Personen zu Beginn und die Maximale Laufzeit festgelegt. Diese
spielen für dieses Projekt keine Rolle, werden aber für die Generierung der Bewegungsdaten benötigt.
Wichtig in dieser Datei sind die Ein- bzw. Ausgänge, welche jeweils mit 2 Koordinaten festgelegt sind. Die Trackingpoints und Messstationen,
welche auch noch in der Datei zu finden sind, spielen für dieses Projekt keine Rolle.  

![ConfigMuenster.dat](https://github.com/Teamprojekt-SS2018/VR_Menschenstroeme/tree/master/Pictures/conf.PNG)  

**Muensterplatz.am_fmt**  
Diese Datei stellt die Triangulation der Simulation zur Verfügung. Auch hier ist das Format der Datei fest vorgeschrieben.
Aus dieser Datei erstellt das Projekt die darzustellende Simulation.
In der Ersten Zeile ist die Anzahl an Punkten und die Anzahl an Dreiecken festgelegt.
In den darauf folgenden Zeilen sind verschiedene Daten festgelegt.  
Einmal die Punkte welche die Dreiecke bilden sowie die jeweiligen Koordinaten der Punkte.  

![Muensterplatz.am_fmt](https://github.com/Teamprojekt-SS2018/VR_Menschenstroeme/tree/master/Pictures/tri_1.png)  

Sowie die eigentlichen Koordinaten der Punkte die dabei zwischen 0 und 1 normiert sind.  

![Muensterplatz2.am_fmt](https://github.com/Teamprojekt-SS2018/VR_Menschenstroeme/tree/master/Pictures/tri_2.png)  

**grid-duisburg02.msh**
Als zweite Option einer Triangulation ist seit dem 25. Juli 2018 auch das Einlesen über eine *.msh* Datei verfügbar. Auch hier ist das Format der Datei fest vorgeschrieben.  
Hier werden die Knoten (Nodes) und die Dreiecke (Elements) durch Markierzeilen beschrieben. Innerhalb der jeweiligen Markierer liegen die Knoten bzw. die Dreiecke. Das MeshFormat und das PhysicalNames spielen für dieses Projekt keine Rolle.  

![Muensterplatz2.am_fmt](https://github.com/Teamprojekt-SS2018/VR_Menschenstroeme/tree/master/Pictures/tri_3.png)  


**VRData.dat**  
Diese Datei stellt die Bewegungsdaten auf der Simulation zur Verfügung.
Hier wird für alle Personen pro Zeitschritt die Aktuelle Position, die Geschwindigkeit und  
die Dichte an dieser Position angegeben.  
Aus dieser Datei erstellt das Projekt die Bewegungsdaten und bewegt die "Personen" entsprechend.  

![VRData.dat](https://github.com/Teamprojekt-SS2018/VR_Menschenstroeme/tree/master/Pictures/move.png)  

## Projektanforderung

Zum ausführen des Projektes wird [Unity](#https://unity3d.com/de) benötigt.
Außerdem muss eine Kompatibilität mit .NET Framework 4.x gegeben sein.

## Produktanforderung

Zum ausführen des Projektes wird [Unity](#https://unity3d.com/de) benötigt.
Außerdem muss eine Kompatibilität mit .NET Framework 4.x gegeben sein.
Falls eine Ausführbare erstellt wurde wird nur .NET Framework 4.x benötigt.

# "Look and Feel" Anforderungen

Das Produkt sollte die Möglichkeiten haben mit einigem Zeitlichem Aufwand realen    
Schauplätzen zu gleichen. Die Simulation sollte realgetreu dargestellt werden.  
Außerdem sollte man beim eintreten in die Simulation sofort dazu in der Lage sein   
abzuschätzen ob bei gegebener Menschenmenge der Platz in der realen Welt knapp werden würde oder nicht.

# Bedienbarkeit und Menschliche Anforderungen

Das Ziel war es die Bedienung des Produkts so intuitiv wie möglich zu gestalten. Dies haben wir durch eine
Intuitive Bedinung und weit verbreitenden Standardvorgehensweisen erreicht.

# Leistungsanforderungen

Zum spielen ist eine Umgebung nötig die Virtual Reality tauglich ist.
Dazu gehört eine Virtual Reality Brille und die zugehörigen Kontroller.

# Betriebs- und Umweltanforderungen

Es bestehen keine Betriebs- und Umweltanforderungen.

# Anforderungen an die Wartbarkeit und den Support

Support wird nicht angeboten, da es sich hier um ein Projekt im Studium handelt.

# Sicherheitsanforderungen

Sicherheitsanforderungen wurden nicht behandelt.

# Gesetzliche Anforderungen

# Offene Fragen

Ab wann das Entity Job System von Unity kann Individuelle Änderungen (in diesem Fall einfärben pro Entität) für jede Entität machen.

# Neue Probleme

Das Ändern der Eigenschaften von einzelnen Entitys ist im Entity Job System noch nicht möglich. Dadurch ist  
in diesem Projekt momentan nicht Möglich eine große Menge an "Personen" darzustellen und gleichzeitig farblich  
zu ändern.

Ein anderes Problem was in diesem Projekt einiges an Arbeit gekostet hat ist die Benutzung von Unity und Git.
Git ist unkompatibel mit Unity, da viele Design Objekte die viel Speicher benötigen benutzt werden. Da Git solch
große Dateien nicht wirklich Unterstütz haben wir Git Large File Storage(LFS) benutzt. Es ermöglicht besser mit
solch großen Dateien umzugehen. Und mit LFS sind leider einige Komplikationen aufgetaucht. So kann zum Beispiel pro Monat nur ein gewisses Datenvolumen verbraucht werden, um Dateien hin und her zu transferieren. Dies ist bei großen Projekten relativ schnell aufgebraucht.

# Migration auf das neue Produkt

Das Produkt muss bei Updates neu Heruntergeladen werden.

# Risiken

Durch die Virtuelle Realität können folgende Nebenwirkungen auftreten:  
    - Übelkeit  
    - Schwindel  
    - Klaustrophobieanfälle  
    - Epilepsieanfälle

# Kosten

Kostenfrei.

# Benutzerdokumentation und Schulung

## Einrichtung des Projektes

### Erster Download des Projektes

Um das Projekt einzurichten muss dieses GitHub Repository gecloned werden und in der  
Unity Version [2018.1.8] geöffnet werden. Das Projekt ist ausführbar sobald es in Unity geöffnet ist.

### Eigene Designs

Alle eigenen Dateien und Designs müssen, damit sie vom Programm erkannt werden, im Ordner 
VRMenschenstroeme\Assets\Resources<\0_SimulationObjects liegen und dürfen keine Kamera Komponente enthalten.

### Simulationn und Aufbau der Simulationn
In diesem Projekt liegt mindestens eine Simulation bei. 
Um eine eigene Simulation zu laden muss eine "Config.Dat" und eine "Simulation.am_fmt" bzw. eine "Simuulation.msh" vorhanden sein.  
Welche Dateien verwendet werden, wird im Manager Objekt im Editor festgelegt.

Alle Namen und Dateien können in Unity eingestellt werden sodass die Benennung keine Rolle spielt.
Es wird empohlen z.B. für "P-Gebäude" die Dateine folgendermaßen zu benennen:  
Config_P-Gebäude.dat     
P-Gebäude.am_fmt  
VRData_P-Gebäude.dat   

## Im Editor

### Manager

Im Manager Gameobjekt können alle Einstellungen die es in diesem  
Programm gibt eingestellt werden.  
Das Manager Objekt befindet sich direkt in der Scene:  
![ManagerScene](https://github.com/Teamprojekt-SS2018/VR_Menschenstroeme/tree/master/Pictures/SceneSelect_Manager.png)  
Im Inspector kann über die Folgende Schaltfläche alles eingestellt werden.    
![Manager](https://github.com/Teamprojekt-SS2018/VR_Menschenstroeme/tree/master/Pictures/Manager.png)  
Im Nachfolgenden sind die einzelnen Felder Beschreibungen zu finden.  

**Files**  
Hier wird bestimmt welche VRData.dat und welche  
Config.dat Dateien benutz werden.  

**Capsule settings**  
Hier werden Einstellungen gemacht die bestimmen mit welchem  
System die "Personen" dargestellt werden. Es gibt 2 Optionen  
Das Entitäten Job System welches für bessere Performanz sorgt  
aber dafür keine Änderung an einzelnen "Personen" zulässt.
Dadurch würde die Färbung nach der Dichte der "Personen"  
weg fallen. Das 2te System wäre das Job System ohne Entitäten.
Hier hat man eine schlechtere Performanz, aber kann jedes Objekt
einzeln verändern, also in diesem Fall färben.  

Durch den Haken bei Entity Job entscheided man sich für oder gegen  
das Entitäten Job System. Die beiden Felder Capsule und Entity Capsule  
sind die Objekte die beiden den beiden verschiedenen Systemen erstellt  
werden. Capsule Material ist welches Material die erstellten "Personen"  
haben. High/Low Density bestimmt in welcher Farbe die "Personen"  
abhängig der Dichte gefärbt werden. Color Count gibt an wie viele  
verschiedene Farben es gibt zwischen denen man gefärbt wird.

**Read configuration**  
Hier muss man keine Sachen eintragen, da diese beiden Daten während  
der Laufzeit von der Map geholt werden.

**Creator settings**  
Hier wird bestimmt in welchem Material der Simulationsboden dargestellt wird.

**Movement**  
Das Feld Time gibt an wie viel Zeit seit dem Start der Simulation  
vergangen ist. Das Feld Time Scale gibt an wie schnell die Simulation  
wiedergegeben wird. Das beinhaltet Rückwärts ablaufend.

**GameState**  
In diesem Feld steht der Zustand in der sich die Simulation momentan befindet.

**Map**  
Hier wird im Feld *Map* das Gameobjekt der Simulation angegeben in der die Skripte  
ReadConfig, ReadMovement und Creator liegen. 
Im Feld *Tablemap* steht das Objekt auf dem die Simulation erstellt wird.
Im Feld *Save Game* Name gibt man   
an in wie der Dateiname für das Abspeichern der Simulation ist. Der Pfad zu den jeweilig  
gespeicherten JSON Dateien ist 05_SaveData.  

### Tisch und Karte
Hier kann die Karte auf dem Tisch angepasst werden.  
Sollte die Karte nicht korrekt auf dem Tisch liegen kann die Position und die Drehung der Karte angepasst werden.  
Um die Karte zu drehen muss das Karten Objekt aufgerufen werden. Dies ist hier zu finden:  
![ManagerScene](https://github.com/Teamprojekt-SS2018/VR_Menschenstroeme/tree/master/Pictures/SceneSelect_Map.png)  
Hier kann nun unter der Transform Schaltfläche die Position und die Drehung angepasst werden.  
![ManagerScene](https://github.com/Teamprojekt-SS2018/VR_Menschenstroeme/tree/master/Pictures/map_transform.png)   
Es wird empfohlen nur die X und Z Position als auch nur die X und Y Drehung anzupassen.  


## In VR

Nach dem Starten des Programms und dem Fertigstellen des Ladens findet sich die Person mit der VR Brille in einem Raum wieder.
In diesem Raum befindet sich ein Tisch, auf der die Eingestellte Simulation mit den darzustellenden "Personen" liegt, sowie ein Regal
auf dem Mehrere Objekte liegen.
Ist die Karte nicht auf dem Tisch liegend so muss im Map Objekt die Karte korrekt auf den ![Tisch](#tisch-und-karte) gelegt werden. Dies ist am besten möglich, sobald die Simulation einmal gestartet ist da dann bereits eine Karte angezeigt wird. 

### Besonderes Objekt Frodo

Frodo kann wie alle anderen Objekte aufgenommen und auf die Map gesetzt werden. Die  
Besonderheit an Frodo ist, dass er ca. 1,77m groß was als Vergleich zur Größe realer  
Menschen bestimmt ist. Des weiteren dient die Position, an welcher Frodo steht, als Einstiegspunkt in die Simulation. Das heißt, das man beim Start an diese Position teleportiert wird.

![Frodo](https://github.com/Teamprojekt-SS2018/VR_Menschenstroeme/tree/master/Pictures/Frodo.png)


### Steuerung

Da die beiden Controller zum Teil verschiedene Aufgaben haben, sind die beiden Controller als *Linke Hand* und *Rechte Hand* aufgeteilt.  
Wichtig ist, das es per SteamVR keine feste Einstellung gibt, welcher Controller Links und welcher Rechts ist, sodass die Reihenfolge auch umgekehrt sein kann. Welcher Controller welche Hand symbolisiert, kann im unteren Viertel des Controllers in VR erkannt werden.  
Im folgenden Bild sind die Knöpfe und Trackpads der beiden Controller beschrieben.

![Controller](https://forums.unrealengine.com/filedata/fetch?id=1111783&d=1460020388)

#### Linker Controller
**Menütaste (1)**  
Mit dieser Taste wird der User in die Simulation teleportiert. Auch hier kann er sich zu Fuß oder per Teleportation fortbewegen.

**Trackpad (2 - 5)**  
Um sich durch den VR Raum zu teleportieren, muss auf dem Controller das Trackpad gedrückt und gehalten werden und auf die
gewünschte neue Position gezeigt werden. Es erscheint ein Gestrichtelter Bogen von der Hand aus zum Bogen. Ein Kreis am Boden  
zeigt die neue Position an. Sind diese Marker Grün kann sich teleportiert werden. Dazu einfach das TrackPad loslassen.  
Sind die Marker jedoch Rot, kann sich nicht an diese Position teleportiert werden. Es muss eine neue Position ausgewählt werden.

**Trigger (7)**  
Mit dieser Taste kann man Objekte aufnehmen an eine andere Stelle setzen. Wenn man ein Objekt in der Hand hält kann man durch  
betätigen der Triggertasten beider Controller und auseinander ziehen oder zusammen schieben des Objekts dessen Größe skalieren.
Wenn ein Objekt auf den Boden fallen gelassen wird, verschwindet dieses.
Außerdem kann man wenn man das Speichern Icon berührt und dann die Triggertaste drückt die Map mit allen Objekten  
die auf der Tischplatte liegen abspeichern. Beim berühren des Load Icons wird die Datei geladen die im zuvor erklärten Save Game Name  
abgespeichert wird.

**Grip (8)**  
Man kann durch die Griptaste seine Größe ändern um einen besseren Überblick zu erhalten, da die "Personen" in der Simulation  
gleich groß wie man selbst ist.

#### Rechter Controller
An diesem Controller ändert sich nur die Funktion des Touchpads. 
Das Touchpad ist wie auf der rechten Seite des Bildes in 4 Teile aufgeteilt.

**Menütaste (1)**  
Mit dieser Taste wird der User in die Simulation teleportiert. Auch hier kann er sich zu Fuß oder per Teleportation fortbewegen.

**Touchpad Links (2)**  
Mit diesem Teil des Touchpads kann man die Simulation zurückspulen. Die Geschwindigkeit der Rückspulung ist hierbei die normale
Geschwindigkeit.

**Touchpad Oben (3)**  
Mit diesem Teil des Touchpads kann man die Simulation anhalten oder mit normaler Geschwindigkeit weiter laufen lassen.

**Touchpad Rechts (4)**  
Mit diesem Teil des Touchpads kann man die Simulation in einer schnelleren Geschwindigkeit ablaufen lassen.  

**Touchpad Unten (5)**  
Mit diesem Teil des Touchpads kann man die Simulation zurück setzen auf den Zeitpunkt 0. Die Simulation ist dannach angehalten.  
Um sie weiter laufen zu lassen muss man den Toucpad Oben oder Rechts drücken.

**Trigger (7)**  
Mit dieser Taste kann man Objekte aufnehmen an eine andere Stelle setzen. Wenn man ein Objekt in der Hand hält kann man durch  
betätigen der Triggertasten beider Controller und auseinander ziehen oder zusammen schieben des Objekts dessen Größe skalieren.
Wenn ein Objekt auf den Boden fallen gelassen wird, verschwindet dieses.
Außerdem kann man wenn man das Speichern Icon berührt und dann die Triggertaste drückt die Map mit allen Objekten  
die auf der Tischplatte liegen abspeichern. Beim berühren des Load Icons wird die Datei geladen die im zuvor erklärten Save Game Name  
abgespeichert wird.

**Grip (8)**  
Man kann durch die Griptaste seine Größe ändern um einen besseren Überblick zu erhalten, da die "Personen" in der Simulation  
gleich groß wie man selbst ist.

# Begriffserklärung
- Unity Editor - Oberfläche von Unity, in der die Einstellungen gesetzt werden.
- User : Person mit VR Brille.
- Editor : Person vor dem Computer, welche den Unity Editor bedient.
- Controller : HTC VIVE - Controller, welcher jeweils eine Hand repräsentiert 