# Erklärung

Die nachfolgenden Anforderungen folgen einer Satzschablone. Die Worte "muss", "soll" und "wird" haben folgende Bedeutung: 
* **muss** = Pflicht-Anforderung
* *wird* = spätere Pflicht-Anforderung, nicht nötig für einen ersten MVP.
* soll = optionale Anforderung, "nice to have"


Die Anforderungen sind nach funktionalen Bereichen gegliedert. 

# 1xx: Interaktionen auf der [Kanban Matrix](../wiki/Glossar#kanban-matrix) 

100. Das System **muss** alle nicht erledigten [Tasks](../wiki/Glossar#task) als Kacheln ([Tiles](../wiki/Glossar#tile)) in einer zweidimensionalen [Kanban Matrix](../wiki/Glossar#kanban-matrix) darstellen. Die Ordnung ist dabei von links nach rechts gemäß des Fertigstellungs-Datums. D.h. Tasks, die noch am längsten Zeit haben, sind links. 

2. Das System **muss** dem [User](../wiki/Glossar#user) ermöglichen, [Tiles](../wiki/Glossar#tile) per Drag and Drop zwischen den [Columns](../wiki/Glossar#column) zu verschieben. 

1. Das System **muss** es dem [User](../wiki/Glossar#user) ermöglichen, einen neuen [Task](../wiki/Glossar#task) mit einem Mausklick anzulegen. Die Daten des Tasks können dabei in einem modalen Fenster eingegeben werden. 

1. Das System **muss** es dem [User](../wiki/Glossar#user) ermöglichen, einen existierenden [Task](../wiki/Glossar#task) in einem modalen Fenster zu editieren. 

1. Das System **muss** es dem [User](../wiki/Glossar#user) ermöglichen, einen Task durch das Ziehen (Drag and Drop) des entsprechenden [Tile](../wiki/Glossar#tile) auf die die "Done"-[Column](../wiki/Glossar#column) abzuschließen.

1. Das System *wird* es dem [User](../wiki/Glossar#user) ermöglichen, die [Tiles](../wiki/Glossar#tile) der "Done"-[Column](../wiki/Glossar#column) per Mausklick aus- und einzublenden. (Bis dahin bleiben immer alle abgeschlossenen Tasks angezeigt.)

1. Das System **muss** es dem [User](../wiki/Glossar#user) ermöglichen, einen existierenden [Task](../wiki/Glossar#task) zu löschen. 

1. Das System **muss** die [Tasks](../wiki/Glossar#task) in allen [Columns](../wiki/Glossar#column) außer "Done" nach folgender Reihenfolge sortieren: 
    1. Anzahl Tage bis Due Date ("dringendste" zuerst), 
    2. dann [Size](../wiki/Glossar#size) (größte zuerst), 
    3. dann [Topic](../wiki/Glossar#topic), alphabetisch


1. Das System **muss** die [Tasks](../wiki/Glossar#task) in der "Done"-[Column](../wiki/Glossar#column) nach Zeitpunkt der Fertigstellung sortieren (jüngste Fertigstellung ganz oben).

1. Das System **muss** dem [User](../wiki/Glossar#user) die Möglichkeit bieten, mittels eines Mausklicks in der [Kanban Matrix](../wiki/Glossar#kanban-matrix) nur die [Tasks](../wiki/Glossar#task) zu einem bestimmten [Topic](../wiki/Glossar#topic) zu sehen, und dann dies wieder rückgängig zu machen (also wieder alles zu sehen).


# 2xx: Konfiguration

200. Das System **muss** dem [User](../wiki/Glossar#user) die Möglichkeit bieten, die Breite der [Columns](../wiki/Glossar#column) in der [Kanban Matrix](../wiki/Glossar#kanban-matrix) so zu konfigurieren, dass unterschiedlich viele [Tiles](../wiki/Glossar#tile) sichtbar sind.

1. Das System soll dem [User](../wiki/Glossar#user) die Möglichkeit bieten, die Breite der [Columns](../wiki/Glossar#column) per Maus anzupassen.

1. Das System **muss** dem [User](../wiki/Glossar#user) die Möglichkeit bieten, seine individuelle [Settings](../wiki/Glossar#settings) anzupassen und zu speichern.

1. Das System *wird* es dem [User](../wiki/Glossar#user) ermöglichen, erledigte [Tasks](../wiki/Glossar#task) älter als ein bestimmtes Alter aus dem  System zu löschen. 



# 3xx: Multi-User-Betrieb

300. Das System **muss** zunächst auf Single-User-Betrieb ausgelegt sein, bei dem der [User](../wiki/Glossar#user) sich vor Benutzung beim System authentifizieren muss. 

1. Das System *wird* es dem [Administrator](../wiki/Glossar#administrator) ermöglichen, mehrere Nutzer für das System anzulegen und zu verwalten. Beim Löschen eines Users werden dabei alle seine Tasks mitgelöscht.

1. Im Multi-User-Betrieb **muss** das System sicherstellen, dass jeder [User](../wiki/Glossar#user) nur seine eigenen [Tasks](../wiki/Glossar#task) und seine eigene [Settings](../wiki/Glossar#settings) sieht und editieren kann.



# 4xx: Kalender-Integration

400. Das System **muss** es dem [User](../wiki/Glossar#user) ermöglichen, für die "Current Week" und die "Next Week" jeweils die [Blocked Hours](../wiki/Glossar#blocked-hours) für jeden Tag anzugeben, die nicht für die Bearbeitung von [Tasks](../wiki/Glossar#task) zur Verfügung stehen.

1. Das System **muss** für jede [Column](../wiki/Glossar#column) (außer "Done", "Nearly Done" und "Later") berechnen und anzeigen, ob die [Tasks](../wiki/Glossar#task) in dieser Spalte zu schaffen sind. Das Ergebnis muss sowohl numerisch wie auch per Warnfarbe (z.B. rot für überplant) dargestellt werden. Dafür zieht das System folgende Daten hinzu: 
   * die Länge des Arbeitstags aus den [Settings](../wiki/Glossar#settings),
   * abzüglich der [Blocked Hours](../wiki/Glossar#blocked-hours),
   * abzüglich des [Distraction Factors](../wiki/Glossar#distraction-factor),
   * und verglichen mit dem Aufwand für die [Tasks](../wiki/Glossar#task) in der [Column](../wiki/Glossar#column), basierend auf dem jeweiligen Wert für die [Task Size](../wiki/Glossar#size)

1. Das System *wird* in der Lage sein, die verfügbare Kalenderzeit statt über direkte Eingabe von [Blocked Hours](../wiki/Glossar#blocked-hours) über das Auslesen des Kalenders des [Users](../wiki/Glossar#user) (z.B. Google Calendar) zu bestimmen.


# 5xx: Administration

500. Das System *wird* dem [Administrator](../wiki/Glossar#administrator) ein Backup der Tasks per Mausklick ermöglichen. 

1. Solange noch kein System-Backup implementiert ist, **muss** das System dem [Administrator](../wiki/Glossar#administrator) einen pragmatischen Workaround zum Backup bieten, z.B. per Datenbank-Dump.

1. Das System *wird* es dem [Administrator](../wiki/Glossar#administrator) ermöglichen, erledigte [Tasks](../wiki/Glossar#task) älter als ein bestimmtes Alter aus dem  System zu löschen, und zwar global für alle [User](../wiki/Glossar#user). 





 
