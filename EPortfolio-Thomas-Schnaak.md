## Recherche & Konzept
### Präsentation

Für die Präsentation des Projekts wurden die Webseiten verschiedener Universitäten untersucht. Auf diesen folgte die Präsentation von Projekten meist demselben Muster: im Zentrum der Seite befindet sich ein Text der das Projekt beschreibt. Dieser ist meist ein Bild und ist ansonsten kaum formatiert. Auf der rechten Seite befinden sich weitere Informationen wie etwa beteiligte Personen oder weiterführende Links.
Diese Struktur soll auch in der Anwendung beibehalten werden. Dabei soll der Beschreibungstext jedoch freier gestaltet werden können. Etwa durch die Einbindung von Videos, Abbildungen oder Quellcode. Um dies umzusetzen, bietet sich die Verwendung eines Markdown Editors an.
Ein weiteres wünschenswertes Feature wäre die Möglichkeit, die gesamte Gruppe kollaborativ an der Beschreibung arbeiten zu lassen.

Mögliche Editoren sind:

*   [SimpleMDE](https://simplemde.com/): ein einfacher Markdowneditor, der über javascript eingebunden werden kann. Er benötigt keine externe Datenbank und läuft unter der MIT Lizenz. Kollaboratives arbeiten ist nicht möglich.
*   [Firepad](https://firepad.io/): ein kollaborativer Editor auch unter der MIT Lizenz. Benötigt extra Accounts für jeden Nutzer und die Daten werden auf einem (amerikanischen) Server gespeichert, was zu Problemen mit dem Datenschutz führen kann.

### Reflexion

[[Paper]](https://link.springer.com/article/10.1007/s11092-015-9229-2) beschreibt die drei folgenden Werkzeuge zur Reflexion:

1.  Lerntagebuch 

    Der Lernende schreibt regelmäßig einen kleinen Beitrag über den Lernprozess. Dies ließe sich leicht in Form eines Blogs auf der Projektseite umsetzen.

1.  Fragebögen

    Der Lernende kann durch Quizzes oder Fragebogen seinen Lernfortschritt überprüfen. Hierfür müsste zum einen auf der Lehrendenseite eine Möglichkeit geschaffen werden die Fragebögen zu erstellen oder bestehende Fragebögen wiederzuverwenden. Diese müssten dann auf der Studentenseite ausgefüllt und ausgewertet werden können.

1.  Interview / Think-aloud 

    Der Lernende spricht über seine Lehrnerfahrung. Für ein reines Onlinetool ungeeignet, auch wenn ein Werkzeug zum Führen der Interviews angeboten werden könnte. 

In diesem Modul soll nur das Lerntagebuch umgesetzt werden. Fragebögen können aber möglicherweise mithilfe der [Quizzes](https://github.com/juliandehne/fltrail/wiki/Peer-Assessment-Axel) umgesetzt werden.

![test](https://i.imgur.com/yFj0I3X.png)

Das Lerntagebuch soll in Blogform gehalten werden. Es soll eine Seite geben, auf der alle Einträge des Nutzers, sowie alle Beiträge von Gruppenmitgliedern, sofern sie die passenden

Sichtbarkeits Einstellungen haben, angezeigt werden. Der Nutzer kann die Einträge bearbeiten oder neue Einträge erstellen, wofür sich eine neue Seite öffnet. Hierbei soll wieder der Markdown Editors zum Einsatz kommen. Jeder Tagebucheintrag besitzt zusätzlich eine Zuordnung zu den Abschnitten des [Research Reports](https://github.com/juliandehne/fltrail/wiki/Research-Report-und-Ablagesystem-f%C3%BCr-Dateien---Johannes-Zei%C3%9Fe) und eine Sichtbarkeit besitzen.

Sichtbarkeit:

*   Nur ich		nur der Ersteller kann diesen Beitrag sehen
*   Gruppe	nur der Ersteller und die Gruppenmitglieder können den Eintrag sehen
*   Alle		jede an dem Projekt beteiligte Person kann den Eintrag sehen

Das Modul muss eine Schnittstelle für das Assessment bieten, damit das Lerntagebuch in der Bewertung berücksichtigt werden kann. 
Sowohl die Projektbeschreibung als auch die Tagebucheinträge sollen zur Bewertung freigegeben werden können.
Es soll die Möglichkeit geben das Lerntagebuch und die Projektbeschreibung zu exportieren etwa als HTML oder PDF.

## Umsetzung

Der finale Commit für das Modul befindet sich im IJournalImplementation Branch

### Frontend

Die Seiten sind unter dem Menüpunkt E Portfolio zu erreichen, dieser sollte nach der Gruppenformation freigeschaltet sein.

![desc](https://i.imgur.com/7USd8Wt.png)

Die Seite beinhaltet zwei Tabs, der Projektbeschreibung und dem Lerntagebuch. Auf der Projektbeschreibungsseite wird die vom Studenten erstellt Beschreibung angezeigt. Dabei wird der in Markdown geschriebene Text im backend in HTML umgewandelt und über die REST-Schnittstelle zurückgegeben. Wurde noch keine Beschreibung erstellt, steht an dieser Stelle ein Standardtext.

Über dem Bearbeiten Knopf gelangt man zu der Beschreibung bearbeiten Seite, über Abschließen kann die Beschreibung zur Bewertung freigegeben werden. Bei Betätigung des Knopfes erscheint ein Bestätigungsdialog, sollte dieser bestätigt werden, kann die Beschreibung nicht mehr bearbeitet werden.

Über den Exportknopf kann eine PDF Datei heruntergeladen werden, welche die Beschreibung und das Lerntagebuch enthält.

Am rechten Rand der Seite befinden sich die Links, diese können über den Mülleimer Knopf gelöscht und über + hinzugefügt werden. Die Anzeige der Gruppenmitglieder an der Seite wurde nicht umgesetzt, da die Seite nicht öffentlich ist und nur von der Projektübersicht erreichbar ist. Dort werden die Gruppenmitglieder und Interaktionsmöglichkeiten mit diesen bereits angezeigt.

![journal](https://i.imgur.com/jeO9aUm.png)

Über den Lerntagebuch Tab wird das Lerntagebuch geöffnet, dort werden die bisher erstellten Tagebucheinträge, nach Erstellungsdatum sortiert, angezeigt. Die Tagebücher können nach gefiltert werden, dabei können entweder nur die eigenen Einträge oder die Einträge der gesamten Gruppe angezeigt werden. Jeder Eintrag kann über den Abschließen Knopf zur Bewertung freigegeben werden. Noch nicht abgeschlossene Einträgen können über den Bearbeiten Knopf verändert werden. Über "Neu" können neue Einträge erstellt werden.

![edit](https://i.imgur.com/C68cVti.png)

Die Seiten zum Erstellen und Bearbeiten der Beschreibung und der Tagebucheinträge sind ähnlich aufgebaut. Der zentrale Bestandteil ist der Markdown Editor. Auf der Tagebuchseite können zusätzlich Sichtbarkeit und Kategorie ausgewählt werden. Als Markdown Editor wurde nicht SimpleMDE, sondern [InscrybMDE](https://github.com/Inscryb/inscryb-markdown-editor) verwendet, dieser basiert auf SimpleMDE wird aber aktuell noch gewartet.


### Backend

Die Rest Schnittstelle bietet folgende Funktionen:


<table>
  <tr>
   <td>URL
   </td>
   <td>Beschreibung
   </td>
  </tr>
  <tr>
   <td>/projectdescription/{projektID}/{studentID}
   </td>
   <td>Liefert das Projectdescription Objekt zu dem abgefragten Studenten und Projekt. Dieses beinhaltet den Beschreibungstext als html und markdown text, die Links und einige Metadaten.
   </td>
  </tr>
  <tr>
   <td>/projectdescription/saveText
   </td>
   <td>Speichert den Projektbeschreibungstext. Die Parameter werden über ein Formular übergeben.
   </td>
  </tr>
  <tr>
   <td>/projectdescription/addLink
   </td>
   <td>Fügt einen Link zur Projektbeschreibung hinzu. Die Parameter werden über ein Formular übergeben.
   </td>
  </tr>
  <tr>
   <td>/projectdescription/deleteLink
   </td>
   <td>Löscht einen Link.
   </td>
  </tr>
  <tr>
   <td>/projectdescription/close
   </td>
   <td>Gibt eine Projektbeschreibung zur Bewertung frei.
   </td>
  </tr>
  <tr>
   <td>/journal/{id}
   </td>
   <td>Liefert den Lerntagebucheintrag mit der entsprechenden ID.
   </td>
  </tr>
  <tr>
   <td>/journal//journals/{student}/{projekt}/{filter}
   </td>
   <td>Liefert alle Tagebucheinträge für den Studenten für das Projekt. (Filter OWN) oder alle Einträge der Gruppe. (Filter ALL) 
   </td>
  </tr>
  <tr>
   <td>/journal/save
   </td>
   <td>Speichert den Eintrag. Die Parameter werden über ein Formular übergeben.
   </td>
  </tr>
  <tr>
   <td>/journal/delete/{id}
   </td>
   <td>Löscht den entsprechenden Eintrag.
   </td>
  </tr>
  <tr>
   <td>/journal/close
   </td>
   <td>Gibt einen Tagebucheintrag zur Bewertung frei.
   </td>
  </tr>
  <tr>
   <td>/eportfolio/pdf/{student}/{projekt}
   </td>
   <td>Liefert eine PDF Datei, gefüllt mit der Projektbeschreibung und den Tagebucheinträgen
   </td>
  </tr>
</table>



### Architektur

Für das Modul sind insgesamt drei Datenbanktabellen nötig, diese können über das journal.sql Skript erstellt werden.

Die Architektur des Backends richtet sich nach den DAO-Service und MVC Design Patterns. Für jede Tabelle existiert eine DAO Klasse, welche sich um die grundlegenden Datenbankzugriffe kümmern. Die Klassen JounrnalService und ProjectdescriptionServie verbinden die DAOs mit der Views, IJournal verantwortet die Schnittstellen zu den anderen Modulen. Die Rest Schnittstellen werden in den Views implementiert.

DAO und Serviceklassen wurden mit JUnit Tests abgesichert. Die Tests erstellen Testdaten in der Datenbank und führen anschließend die zu testenden Methoden aus. Anschließend werden die Testdaten wieder gelöscht. 


### Externe Frameworks

Das Modul verwendet zwei externe Frameworks:

commonmark-java für die Umwandlung von Markdown zu HTML, es wird in den Konstruktoren der Projectdescription und des Journals verwendet. Die aus der Datenbank entnommenen Markdown Texte werden damit in HTML Strings umgewandelt und zusätzlich an den Objekten gespeichert. Im Frontend werden sie dann an den entsprechenden Stellen eingefügt.

Markdown2Pdf für die Umwandlung von Markdown zu PDF. Alle Markdown Texte die dem Export hinzugefügt werden sollen werden in einen String gespeichert und an Markdown2Pdf übergeben. Das Framework liefert, dann ein Byte Array, aus welchem die Datei erstellt werden kann. Die Schnittstelle zu Markdown2Pdf verwendet einfache Lambda Ausdrücke.

## Anmerkungen

Der PDF Export sollte die Abschnitte des Researchreports mit den passenden Tagebucheinträgen kombinieren. Die Funktionen hierfür sind im Backend teilweise implementiert. Auch sollte der Reseachreport in das EPortfolio Objekt für das Assessment hinzugefügt werden. Die Schnittstelle zum Abruf der Reports war zum Zeitpunkt der Abgabe noch nicht fertig. 

Auch sollte der Export das Byte-Array direkt Base64 kodiert durch die Rest Schnittstelle schicken. Anschließend sollte das Ergebnis im Frontend  zu einer Datei umgewandelt und angezeigt werden. Obwohl auf beiden Seiten der Base64 String gleich war, wurden im Frontend nur leere PDFs erstellt. Als Notlösung wird die Datei jetzt auf der Server zwischengespeichert und als ganzes an Rest gegeben. Wenn die Owncloud fertig implementiert wurde könnte die Datei direkt dort gespeichert werden und nur ein Link weitergereicht werden.

Das Lerntagebuch sieht momentan vor, dass neben jedem Eintrag das Profilbild des Erstellers angezeigt wird, dieses war zum Zeitpunkt der Abgabe noch nicht verfügbar.

Die Test funktionieren nur, wenn die Journal, Link und ProjectDescription Tabellen leer sind, hier sollte Martins InMemory Datenbank verwendet werden.
