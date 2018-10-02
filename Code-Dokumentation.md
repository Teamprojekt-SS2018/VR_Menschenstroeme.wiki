
1. [Manager Data](#manager-data)
2. [Read Config](#read-config)
3. [Read Movement](#read-movement)
4. [Creator](#mandat-einschränkungen)
5. [Job Systems](#job-systems)  
   5.1 [Entiäten Job System](#entitäten-job-system)  
   5.2 [Move Script Job](#move-script-job)  
6. [SteamVR Teleport](#steamvr-teleport)
7. [Save and Load](#save-and-load)
8. [Delete Object On Ground](#delete-object-on-ground)
9. [Load Prefabs In Rescources](#load-prefabs-in-rescources)
10. [VRController Input](#vrcontrolle-input)
11. [VRController Touchpad](#vrcontroller-touchpad)
12. [VRInteractable Object](#vrinteractable-object)
13. [Apply Map Scale](#apply-map-scale)

 
# Manager Data

Dieses Skript wird auf ein Gameobjekt gezogen und ist  ein MonoSingelton. Dass beudeuted  
es gibt von diesem Skript immer nur eine Instanz. Es fungiert hauptsächlich  
als Datenobjekt um Daten wie Variablen und generelle Eigenschaften des Programms
zusammen zu tragen.

Dabei sorgt das Managerobjekt dafür, dass Skripte, die auf ReadMovement oder ReadConfig  
zugreifen müssen erst nach deren Initialisierung ausgeführt werden. Dies wird  
realisiert durch eine Übergeordnete Funktion welche alle Funktionen die auf ReadMovement und  
ReadConfig warten in eine Liste von Actions schreibt und diese nach der Initialisierung  
nacheinander ausführt.

Zusätzlich wird in diesem Skript auch noch entschieden welches Job System benutzt wird,   
das Entitäten Job System oder das normale Job System. Auf diese Job Systeme wird später  
eingegangen. Hierbei werden alle "Personen" instanziiert und falls das normale Job System  
benutzt wird werden die "Personen" zusätzlich zur normalen Funktionalität noch abhängig  
von der Dichte eingefärbt.

# Read Config

Hier werden die Einstellungen aus der "Config.dat" und ".am\_fmt" bzw. ".msh" gelesen. Auch werden  
hier die Listen der Eingänge, Ausgänge und Messpunkte gespeichert. Die Auswahl welche  
Config Datei dabei eingelesen wird ist hierbei im Manager abgespeichert.

Aufgrund der besonderen Datenstruktur ist das Einlesen der Daten unweit komplizierter.  
So muss geprüft werden welche Zeile der Datei vorangeht und anhand dieser die Einstellungen getroffen werden.

Es wird unterschieden ob eine ".am\_fmt" oder eine ".msh" eingelesen werden soll:  

Aus der "am\_fmt" werden die Punkte und die Dreiecke gelesen und in eine Liste geschrieben.
In der oberen Hälfte der am\_fmt stehen die Dreiecke, dargestellt durch die eindeutige  
Nummer von Punkten und zwar immer zwei in einer Zeile. In der unteren Hälfte befinden  
sich die normierten Koordinaten der Punkte. Der Erste Punkt ist dabei ganz oben, der  
letzte am Ende der Datei. Auch hier befinden sich wieder zwei Punkte in einer Zeile.

Aus der "msh" werden ebenfalls die Punkte und Dreiecke gelesen und in eine Liste geschrieben.
Die Punkte werden hier von den beiden "Nodes" Markieren eingegrenzt, die Dreiecke durch die beiden "Elements" Markierer.
Die Punkte werden durch ihre ID (Spalte 1) und ihre Position (Spalte 2 und 3) dargestellt.  
Die Dreiecke werden auch durch ihre ID repräsentiert. Die zugehörigen Punkte stehen hier in Spalte 5-7.

**Datenstruktur**
Die Punkte stehen relativ simpel in einer Liste von Punkten, bei denen jeder Punkt eine eigene Struktur ist (vgl. ![Structs](#structs)).  
Die Dreiecke sind in einem Array der dreifachen Länge gespeichert und die einzelnen Knoten nach einander eingetragen.
Dabei wird jedes Dreieck durch 3 Array Einträge repräsentiert. So ist z.B. list[1], list[2], list[3] das erste Dreieck. 
list[61], list[62], list[63] bilden allerdings erst das 21te Dreieck.

# Read Movement

Dieses Modul liest die Bewegungsdaten aus der "VRData.dat". Auch hier wird im Manager  
festgelegt welche "VRData.dat" eingelesen werden soll.

Aus der "VRData.dat" werden die Bewegungsdaten der Personen Zeile für Zeile eingelesen.
Da alle Personen für einen Zeitschritt untereinander stehen, kann sobald wieder die  
"Person 1" auftaucht, ein neuer Zeitschritt angelegt werden. Zu jeder Person werden die  
Koordinaten, die aktuelle Geschwindigkeit und die aktuelle Dichte gespeichert.

# Creator

Dieses Module erstellt aus der Triangulation der ".am\_fmt"-Datei ein Mesh, auf dem  
sich bewegt werden kann. So wird gewährleistet, dass jede Triangulation eingelesen  
werden kann und im 3D Raum dargestellt werden kann. Die Variable **mesh.uv** ist hierbei  
ein Array mit 2D Koordinaten welche auf den gleichen Punkten liegen wie die normierten  
Punkte aus der ReadConfig Datei und somit ein Mapping von Texturen auf ein 3D Model ermöglichen.

Zusätzlich gibt es im Creator Skript die Möglichkeit Löcher, also Stellen ohne Dreicke der  
Triangulation die keine Ränder der Simulation sind mit Rändern zu kennzeichnen.

# Job Systems

Um die Performanz zu erreichen eine große Menge an Objekten gleichzeitig zu bewegen und zu  
Rendern, haben wir das C# Job System bzw. das Unity Entitäten Job System verwendet.

Beim normalen Programmieren mit Unity hat man einen großen Verlust an Performanz, da viel mit  
Referenztypen gearbeitet wird und Daten dadurch im Speicher verteilt sind. Da aber Daten und  
Verhalten von Gameobjekten sehr von einander abhängig sind, hat man einen großen Performanz  
Verlust durch die vielen Referenzen. Außerdem werden oft mehr Daten verarbeitet wie man  
eigentlich benötigt. Zusätzlich ist Unity single threaded organisiert, was zusätzlich zu  
großen Performanzverlusten führt.

In unserem Projekt wird die Erstellung der "Personen" vom Manager ausgeführt.
Und die Bewegung und Einfärbung wird von einem Job System gemacht.  
Wir haben nun die Entscheidung getroffen ein Entitäten Job System und ein normales  
Job System zu implementieren.

# Entiäten Job System

Hier wird ein Entitäten Job System benutzt. Um das zu verstehen müssen wir erstmal wissen was  
eine Entität ist. Eine Entität ist eine Referenz zu Daten. Es werden also z.B. Positionen etc.  
in Komponenten gesepeichert. Entitäten besitzen dann Komponenten in denen eben Daten stehen.  
Um nun mit Entitäten umzugehen werden Systeme genutzt um sie zu bearbeiten. Das macht Entitäten  
in Unity sehr leicht gewichtig.

![Entitäten](./CodeDokuPictures/Entitäten.png)
[Quelle zu Entitäten und diesem Bild](http://infectedbytes.com/de/node/52)

In diesem Bild wäre das Beispiel das ein CombatSystem nur Entitäten mit den Daten der  
Stats-Komponente bearbeitet.

Ein System Filter also alle Entitäten nach Eigenschaften und behandelt dann alle gefundenen  
Entitäten bei der Ausführung des Jobs gleich.

# Job System

In diesem Skript wird ein normales Job System aufgebaut, was bedeuted, dass wie beim Entitäten Job System  
ein System benutzt. In diesem Fall werden aber keine Entitäten angesprochen, sondern normale Gameobjekte,  
welche nicht leicht gewichtig sind und viele Daten mitgeben werden die wir nicht benötigen bzw. selber  
schwergewichtig sind z.B. Transform, MeshRenderer...

# SteamVR Teleport

Für das Teleportieren in unserem Projekt haben wir das Standard Asset SteamVr benutzt. Für genauere Details  
zur Benutzung siehe [SteamVR](https://unity3d.college/2017/05/16/steamvr-locomotion-teleportation-movement/).
Wir haben eine kleine Änderung am Skript SteamVR->InteractionsSystem->Teleport->Scripts->Teleport.cs getätigt.  
Die Funktion Update, Zeile 232, wurde so abgeändert, dass nur einer von beiden Controllern zur Teleportation
genutzt werden kann. Dies wird benötigt da, das Toucpad auf den jeweiligen Controllern verschiedene  
Funktionen erfüllt.

# Save and Load

Im Skript SaveLoad\_PlacedObjects sind Funktionen zum speichern und laden der Simulation implementiert.  
Die Simulation wird als JSON Datei im Ordner 05\_SaveData abgespeichert. Alle Designobjekte, die auf der
Tischplatte liegen und mit dieser kollidieren, werden als eine JSON-Datei abgespeichert. Das Laden ist eine
normale Funkion zum Laden von JSON.

# Delete Object On Ground

Design Objekte, die mit dem Boden kollidieren, werden gelöscht.

# Load Prefabs In Rescources

Mit diesem Skript werden Design Objekte aus dem Ordner Resources/0\_SimulationObjects geladen und in bestimmter
Größe erstellt. 6 Design Objekte werden hierbei auf dem Gameobjekt Shelf\_1 dargestellt.
Außeredem werden beim Betätigen der Next oder Previous Gameobjekte die nächsten 6 Design Objekte im Ordner  
auf dem Regal dargestellt.

# VRController Input

In diesem Skript werden alle Aktionen die man mit den VR Controllern ausführen kann implementiert.  
Das beinhaltet das greifen von Objekten, das skalieren dieser und das Verschieben. Außerdem kann die eigene Größe
verändert werden. Zusätzlich wurde das Teleportieren in die Simulation in diesem Skript implementiert. Zum
Interagieren mit den Designobjekten wird zum Teil das Skript VRInteractable Object (#vrinteractable-object) benötigt.

# VRInteractable Object

In diesem Skript werden viele Funktionen der Controller implementiert.
Diese sind: 
	- Das Teleportieren in die Simulation
	- Das greifen sowie die Skalierung eines gegriffenen Objekts
	- Das ändern der Spielergröße


# VRController Touchpad

In diesem Modul wird das Touchpad eines VR Controllers in 4 Buttons zerteilt diese sind 
Start/Stop/Vorwärts/Rückwärts/Zurücksetzen.

# Apply Map Scale

Diese Skript ist dazu da das erste Kind Gameobjekt, des Objektes an dem dieses Skript angelegt ist, auf die Größe  
der Simulation anzupassen. 
Da das \"HumanScale\" aka. Frodo Objekt standartmäßig die Größe 1,77m hat muss seine 
Skalierung an die Simulation angepasst werden, da dieser nicht mehr die Standart Skalierung hat.









