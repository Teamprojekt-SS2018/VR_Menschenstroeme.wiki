# MeshCreator
 
## Creator.cs  
Dieses Module erstellt aus der Triangulation der ".am_fmt"-Datei ein Gitter, auf dem sich bewegt werden kann.  
So wird gewährleistet, dass jede Triangulation eingelesen werden kann und im 3D Raum dargestellt werden kann. 
### Start()
Die Start Methode holt sich aus der *ReadConfig* die nötigen Parameter und erstellt anhand dieser die nötigen Gitter (Z.23f).  
Wenn zu dem Standard Gitter auch ein Teleport Gitter erstellt werden soll (Einstellbar im Unity Editor), wird die *Init* Methode der *TeleportAreaMeshcreator* erstellt.  
### createFloorMesh()
Hier wird das Gitter generiert in dem eine Leere *Mesh* Struktur angelegt wird, das Material in die entsprechenden Objekte geladen wird, sodass diese die Karte im 3D Raum anzeigen.

Die Zeilen 45ff erstellen nun das Gitter, in dem die Punkte ("am_fmt" oberer Teil) eingelesen werden und als Vector3 (Drei Punkte des Dreiecks in Koordinaten Struktur) danach  werden die Punkte als Vector2 (in Koordinaten Struktur eingelesen). 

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
### ReadConfigDat

# Save and Load
# SimulationsObjects
# VRControll