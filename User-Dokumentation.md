# Erster Download des Projekts
Um das Projekt einzurichten muss dieses GitHub Repository gecloned werden und in der Unity Version [2018.1.8] geöffnet werden. Außerdem muss eine Kompatibilität mit .NET Framework 4.x gegeben sein.

Das Projekt ist ausführbar sobald es in Unity geöffnet ist.

# Eigene Dateien und Designs
Alle eigenen Dateien und Designs müssen, damit sie vom Programm erkannt werden, im Ordner VRMenschenstroeme\Assets\Resources<\0_SimulationObjects liegen und dürfen keine Kamera Komponente enthalten.

# Karten und Aufbau der Karten
In diesem Projekt liegt mindestens eine Karte bei. 
Um eine eigene Karte zu laden muss eine "Config.Dat" und eine "Karte.am_fmt" vorhanden sein. Diese Karten werden normalerweise zur Verfügung gestellt und sollten nicht von Hand erstellt werden!
Welche Karte verwendet wird, muss man über die Konfigurationsdatei welche man im Manager setzen kann ausgewählt wird.

Alle Namen und Dateien können in Unity eingestellt werden sodass die Benennung keine Rolle spielt.
Es wird empohlen: z.B. für "P-Gebäude"
Config_P-Gebäude.dat     
P-Gebäude.am_fmt  
VRData_P-Gebäude.dat   

## Config.Dat
Die Config Datei beschreibt die Eintellungen der Karte. Das Format dieser Config Datei ist fest vorgegeben, daher ist es empfohlen diese Dateien nicht von Hand zu erstellen, sondern diese sich von Frau Dr. Axthelm generieren und zur Verfügung stellen zu lassen.  
In dieser Config datei wird die Charakteristische Länge der Karte und damit die Größe der Simulation eingestellt.
Ebenso wird hier die charakteristische Zeit in Sekunden und die Maximale Dichte von Personen pro Quadratmeter Festgelegt.  
In dieser Datei sind außerdem die Anfangsbedingungen, also die Anzahl der Personen zu Beginn und die Maximale Laufzeit festgelegt. Diese spielen für dieses Projekt keine Rolle, werden aber für die Generierung der Bewegungsdaten benötigt.
Wichtig in dieser Datei sind die Ein- bzw. Ausgänge, welche jeweils mit 2 Koordinaten festgelegt sind. Die Trackingpoints und Messstationen, welche auch noch in der Datei zu finden sind, spielen für dieses Projekt keine Rolle.

## Karte.am_fmt
Diese Datei stellt die Triangulation der Karte zur Verfügung. Auch hier gilt: Nicht von Hand erstellen sondern sich von Frau Dr. Axthelm generieren und zur Verfügung stellen lassen.
In der Ersten Zeile ist die Anzahl an Punkten und die Anzahl an Dreiecken festgelegt.
Aus dieser Datei erstellt das Projekt die darzustellende Karte.

## VRData.dat
Diese Datei stellt die Bewegungsdaten auf der Karte zur Verfügung. Auch hier gilt: Nicht von Hand erstellen sondern sich von Frau Dr. Axthelm generieren und zur Verfügung stellen lassen.
Hier wird für alle Personen pro Zeitschritt die Aktuelle Position, die Geschwindigkeit und die Dichte an dieser Position angegeben. Aus dieser Datei erstellt das Projekt die Bewegungsdaten und bewegt die "Blobs" entsprechend.

# Erster Start
Beim ersten Start des Projektes über Unity müsste der Bildschirm ungefähr so aussehen:

Sollte nun keine Szene ausgewählt sein, oder der Bildschirm anders aussehen, muss im Assets Bereich die Szene "TODO: NAME DER SZENE" ausgewählt werden. 
## TODO: Name der Szene
Um die Kartenansicht starten zu können muss in den Einstellungen die Karten Config Datei ausgewählt werden. Über diese Config Datei werden alle weiteren Einstellungen getätigt und gefunden.
## Die Tischansicht
Um die Tischansicht zu Starten muss in den Einstellungen die Karten Config ausgewählt werden. Über diese Config Datei werden alle weiteren Einstellungen getätigt und gefunden.
In der Tischansicht kann die aktuell geladene Karte mit Designobjekten versehen werden und ebenso geladen werden. 
Diese Szene besteht aus einem Tisch auf dem die Karte projeziert und angezeigt wird, einem Regal und zwei Knöpfen. zum Speichern und Laden des Designs.  
Im Regal werden die Verschiedenen vorgefertigten Gebäuden angezeigt und diese können mithilfe der darunter angelegten Knöpfe durchgeschaltet werden.

## Nach der Einrichtung
Um nun das Projekt zu starten muss im Unity Editor die "Play" Taste betätigt werden. Das Projekt muss je nach dem welche Daten und wie Viele Personen geladen werden sollen eine Weile Laden. Daher bitte Geduld haben und nichts übereilig abbrechen.

# Der Start
Nach dem Betätigen der Play Taste und dem fertigstellen des Ladens findet sich die Person mit der VR Brille in einem Raum wieder. In diesem Raum befindet sich ein Tisch, auf der die Eingestellte Karte mit den darzustellenden "Personen" liegt, sowie ein Regal auf dem Mehrere Objekte liegen. Fortbewegen kann sich der Spieler zu Fuß, sofern es der Raum erlaubt oder Per Teleport.

## Teleportieren im Raum
Um sich durch den VR Raum zu teleportieren, muss auf dem Controller das Trackpad gedrückt und gehalten werden und auf die gewünschte neue Position gezeigt werden.  
Es erscheint ein Gestrichtelter Bogen von der Hand aus zum Bogen. Ein Kreis am Boden zeigt die neue Position an.  
Sind diese Marker Grün kann sich teleportiert werden. Dazu einfach das TrackPad loslassen.  
Sind die Marker jedoch Rot, kann sich nicht an diese Position teleportiert werden. Es muss eine neue Position ausgewählt werden.

## Erstellen einer Karte
Auf dem zuvor erwähnten Regal liegen Objekte die verwendet werden können um auf den Tisch gelegt zu werden und eine Karte mit ihnen zu dekorieren. Als Beispiel, um ein Gebäude auf der Karte zu platzieren muss das ausgewählte Gebäude mit dem Controller genommen werden (zum Greifen den Hintern Knopf drücken), der "Halten" Knopf muss dabei gedrückt bleiben. Mit dem zweiten Controller kann das Gebäude (ebenfalls mit dem hinteren Knopf) auf die gewünschte Größe Skaliert werden. Um das Gebäude nun auf der Karte zu platzieren muss der Halten Knopf losgelassen werden, sobald das Gebäude an der richtigen Position steht. 

### Speichern der Erstellten Karte
Um die Karte mit den Platzierten Gebäuden zu Speichern, muss einfach die Speichern Schaltfläche gedrückt werden (hineingreifen und "Halten/Auswählen" drücken).

### Laden einer Erstellten Karte
Um eine Erstellte Karte zu Laden muss diese wie oben beschrieben benannt werden und die Laden Schaltfläche gedrückt werden (hineingreifen und "Halten/Auswählen" drücken).

## Starten der Simulation
Ist die Karte fertig aufgebaut und gespeichert, kann die Simulation gestartet werden. Hierzu muss auf dem Controller die Menütaste gedrückt werden.

# Simulation
Ist die Simulation gestartet wird der User in die Karte teleportiert. Auch hier kann er sich zu Fuß oder per Teleportation fortbewegen.  
Um sich besser umsehen zu können, kann der User die Seiten Tasten auf dem Controller drücken, um so die Kamera, und damit die eigene Größe anzuheben.
Die Simulation beendet sich nicht. Das Ende ist daran erkennbar, dass sich die Männchen nicht mehr bewegen.


# Begriffserklärung
- Unity Editor - Oberfläche von Unity, in der die Einstellungen gesetzt werden.
- User : Person mit VR Brille.
- Editor : Person vor dem Computer, welche den Unity Editor bedient.
- Controller : HTC VIVE - Controller, welcher jeweils eine Hand repräsentiert 






