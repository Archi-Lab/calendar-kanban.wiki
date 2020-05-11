In diesem Abschnitt geht es um die Umsetzung der einzelnen Anforderungen. Auf die technische Umsetzung wird jedoch im Abschnitt [Technik](Technik) eingegangen.<br>
_Alle genutzten Screenshots sind Vorabversionen_

### 1XX Anforderungen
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


### 300 Anforderung
Durch die Anforgerung 300 muss der Nutzer sich vor der Nutzung authentifizieren. Daher ist eine Login-Maske von nöten.
In dieser Maske findet der Nutzer die intuitiven Felder "Nutzername" und "Passwort", welche er befüllen kann. Außerdem findet sich ein kurzer Wilkommenssatz.

![Login.png](https://github.com/Archi-Lab/calendar-kanban/blob/develop/imgWiki/Login.png)

