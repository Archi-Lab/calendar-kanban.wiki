In diesem Abschnitt geht es um die Umsetzung der einzelnen Anforderungen. Auf die technische Umsetzung wird jedoch im Abschnitt [Technik](Technik) eingegangen.<br>
_Alle genutzten Screenshots sind Vorabversionen_

### 1XX Anforderungen (& 203)
Wenn man sich die Anforderungen 100 bis 109 anschaut, macht es am meisten Sinn, diese Funktionen möglichst auf ein Maske unterzubringen. Das liegt daran, dass es alles Funktionen sind, die der Nutzer möglichst schnell Grifbereit haben möchte, ohne sich durch einige Masken durchklicken zu müssen. Daher ergibt sich folgende Maske:

![Hauptseite.png](https://github.com/Archi-Lab/calendar-kanban/blob/develop/imgWiki/Hauptseite.png)

Der Nutzer gelang über das Zahnrad, welches meist intuitiev mit Einstellungen in Verbinung gebracht wird, zu seinen persönlichen Einstellungen. Mit hilfe des "+"-Button hat der Nutzer die Möglichkeit, einen neuen Task anzulegen. Betätigt er diesen erscheint folgendes Formular:

![HauptseiteNeu.png](https://github.com/Archi-Lab/calendar-kanban/blob/develop/imgWiki/HauptseiteNeu.png)

Im formular kann der Nutzer dann die entsprechenden Daten eintragen und somit seinen neuen Task definieren. In den Spalten wird immer nur der Titel der Task angezeigt.
Mit hilfe der Suchleiste kann der Nutzer nach Tasks mit einer bestimmten Beschreibung suchen.
In der Kategorie-Box kann der Nutzer bequem nach Tasks einer bestimmten Kategorie suchen.
Die Sortierung kann durch die Box daneben eingestellt werden. Sie kann Alphabetisch, nach Kategorie(Alphabetisch), nach dringlichkeit oder nach der Größe(Size) sortiert werden.

Die Mehrfachauswahl bietet dem Nutzer die möglichkeit, mehrere Tasks auf einmal zu verschieben. Diese muss expeziet angeschaltet werden. Außerdem kann der Nutzer einstellen, ob er ereldigte Tasks in der "Done"-Spalte anzeigen möchte.

Der Export-Button erstellt einen Abzug der derzeitigen Tasks die sich noch im System befinden. "Alte Task löschen" löscht alle erledigten Tasks aus dem System, die länger als vier Monate als erledigt gekennzeichnet sind.

Abschließend bleibt noch der "Logout"-Button.

Der Nutzer kann durch einen doppelklick auf die Task das Formular mit den ausgefüllten Daten öffnen und sie somit bequem bearbeiten.

![HauptseiteGeladen.png](https://github.com/Archi-Lab/calendar-kanban/blob/develop/imgWiki/HauptseiteGeladen.png)

### 2XX & 4XX
Alle Anforderungen die sich auf den Bereich von Einstellungen und nicht auf das direkte Interagieren von Task beziehen, befinden sich in der unteren Maske.
![Settings.png](https://github.com/Archi-Lab/calendar-kanban/blob/develop/imgWiki/Settings.png)


### 300 Anforderung
Durch die Anforgerung 300 und 302 muss der Nutzer sich vor der Nutzung authentifizieren. Daher ist eine Login-Maske von nöten.
In dieser Maske findet der Nutzer die intuitiven Felder "Nutzername" und "Passwort", welche er befüllen kann. Außerdem findet sich ein kurzer Wilkommenssatz.

![Login.png](https://github.com/Archi-Lab/calendar-kanban/blob/develop/imgWiki/Login.png)

### 301 & 5XX

Aus den Anforderungen die sich auf das Administrieren des Systems fokusieren, hat sich folgende Maske ergeben
![[admin.png]](https://github.com/Archi-Lab/calendar-kanban/blob/develop/imgWiki/Admin.png)
Dort kann der Nutzer einfach seinen "Distraction Factor" angeben und die Zahl für die <n>-Weeks-Spalte eintragen. Außerdem kann bequem über die Schaltflöche "Neue Kategorie" eine neue Kategorie für Tasks erstellt werden. Nach betätigung dieses Buttons wird ein Formular, genau wie auf der Hauptseite, am rechten Bildschirmrand geöffnet. Dort kann dann eingestellt werden, wie die Kategorie heißt und welche Farbe sie zugeordnet bekommt. Soll eine Kategeorie gelöscht oder bearbeitet werden, finden sich in der dafür vorgesehen Tabelle die Schaltflächen.

Über diese Maske werden ebenfalls die Arbeitsstunden für die einzelnen Tage festgelegt. Initialisiert werden diese mit 8h pro Tag, außer am Wochenende. Ebenfalls wird hier eingestellt, welche Zeitkategorie, wie viel Zeit zugeordnet bekommt.

_Abschnitt für Blocked Hours und Kalender Verknüpfung_

Alle Änderungen die in dieser Maske durchgeführt werden, werden automatisch gespeichert. Somit muss der Nutzer nicht automatisch auf einen "Speicher"-Knopf drücken.

Über diese Maske kann der Admin bequem einen Nutzer anlegen bzw. bearbeiten. Das Bearbeiten eines Nutzers funktioniert wie das Bearbeiten eines Tasks. Ein doppelklick auf einen Nutzer und es öffnet sich ebenfalls ein Formular an der rechten Seite des Bildschirms. Über "Nutzer anlegen" gelangt der Admin auch in dieses Formular.<br>
Um ein Export für einen Nutzer durchzuführen, besitzer jeder Nutzereintrag einen eigenen Knopf. Das gleiche gillt für den Löschen-Button.<br>
_Mit der Suchleiste kann der Admin nach einen bestimmten Nutzernamen suchen._
Der Admin hat ebenfalls die Möglichkeit, alle Tasks die älter als vier Monate und erledigt sind zu Löschen.