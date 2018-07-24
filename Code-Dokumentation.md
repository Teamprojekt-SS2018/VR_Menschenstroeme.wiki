# MeshCreator
 
## Creator.cs  
Dieses Module erstellt aus der Triangulation der ".am_fmt"-Datei ein Gitter, auf dem sich bewegt werden kann.  
So wird gewährleistet, dass jede Triangulation eingelesen werden kann und im 3D Raum dargestellt werden kann. 
### Start()
Die Start Methode holt sich aus der *ReadConfig* die nötigen Parameter und erstellt anhand dieser die nötigen Gitter (Z.23f).  
Wenn zu dem Standard Gitter auch ein Teleport Gitter erstellt werden soll (Einstellbar im Unity Editor), wird die *Init* Methode der *TeleportAreaMeshcreator* erstellt.  
### createFloorMesh()
Hier wird das Gitter generiert in dem eine Leere *Mesh* Struktur angelegt wird, das Material in die entsprechenden Objekte geladen wird, sodass diese die Karte im 3D Raum anzeigen.

Die Zeilen 45ff erstellen nun das Gitter, in dem die Punkte und Dreiecke ("am_fmt") aus der ReadConfig geholt werden

### createFence()
TODO

### Dictionary

## TeleportAreaMeshCreator
Vorgefertigte Klasse um den Teleportier Bereich zu erstellen-
# Movement
## CreateBlobs.cs
Dieses Modul erstellt die Figuren welche sich über die Karte bewegen.  
Dazu wird jeder Figur die ReadConfig mit übergeben.  
Aus der "VRDate.dat" werden die Koordinaten und relevanten Daten gelesen und pro Person gesetzt.  
So wird für jede Person in der Datei die Koordinaten, die Form und die Größe übergeben.

## MoveScript.cs
Diese Klasse repräsentiert eine Figur.  
In ihr wird eine Liste an Positionen, die Farben der hohen und niedrigen Dichte und die Zeit pro Zeitschritt festgelegt.  
### FixedUpdate()
Wird gereade nicht pausiert, sorgt diese Methode für die Bewegung der Figuren. Hier wird die Figur von der aktuellen Position an die nächste Position bewegt (Z.30).  
# Parser
## Helper.cs
### SplitWhitespace()
Methode welche benutzt wird um das besondere Format der Dateien zu Parsen und die Zeilen anhand der Leerstellen zu teilen.
## ReadConfig.cs
Hier werden die Einstellungen aus der "Config.dat" und ".am_fmt" gelesen. 
Auch werden hier die Listen der Eingänge, Ausgänge und Messpunkte gespeichert.   
### Awake()
Sobald das Projekt gestartet ist, Werden die beiden einlese Methoden gestartet.  
### Getter Methoden
Verschiedene Methoden um die Datenstrukturen zu verteilen.
### ReadConfigDat()
Aufgrund der besonderen Datenstruktur ist das Einlesen der Daten unweit komplizierter. So muss geprüft werden welche Zeile der Datei vorangeht und anhand dieser die Einstellungen getroffen werden.
### ReadTriangulation()
Aus der "am_fmt" werden die Punkte und die Dreiecke gelesen und in eine Liste geschrieben.  
In der oberen Hälfte der am_fmt stehen die Dreiecke, dargestellt durch die eindeutige Nummer von Punkten und zwar immer zwei in einer Zeile.  
In der unteren Hälfte befinden sich die normierten Koordinaten der Punkte. Der Erste Punkt ist dabei ganz oben, der letzte am Ende der Datei. Auch hier befinden sich wieder zwei Punkte in einer Zeile.
## ReadMovement.cs
Dieses Modul liest die Bewegungsdaten aus der "VRData.dat".
### Awake()
Beim Start des Projekts wird das einlesen gestartet.
### ReadMovementDat()
Hier wird aus der "VRData.dat" die Bewegungsdaten der Personen Zeile für Zeile eingelesen.  
Da alle Personen für einen Zeitschritt untereinander stehen, kann sobald wieder die "Person 1" auftaucht, ein neuer Zeitschritt angelegt werden. Zu jeder Person werden die Koordinaten, die aktuelle Geschwindigkeit und die aktuelle Dichte gespeichert.
## Structs
Hier werden die verschiedene Datenstrukturen gespeichert und verwaltet.
### Entrance
### Exit
### Point
### Person.Position
# Save and Load
# SimulationsObjects
# VRControll