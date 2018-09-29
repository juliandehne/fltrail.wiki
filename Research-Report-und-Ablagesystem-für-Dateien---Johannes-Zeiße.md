# Einleitung
"Der Forschungsbericht ist ein Forschungsdokument, das grundlegende Aspekte des Forschungsprojekts enthält"

# Recherche

## Research Report

Forschungsergebnisse werden oft in schriftlicher Form präsentiert. Oft hängt der praktische Nutzen solcher Forschungsarbeiten von ihrer Präsentation ab. Dabei ist ein Forschungsbericht (Research Report) ein schrifltiches Dokument, das Schlüsselaspekte des Forschungsprojektes enthält. Der Forschungsbericht ist ein Medium um die Forschungsergebnisse von Forschungsprojekten mit anderen Menschen in der Wissenschaft zu teilen. Außerdem ist er eine gute Möglichkeit, Forschungsergebnisse für zukünftige Referenzen zu erhalten. Jedoch werden Forschungsergebnisse schnell wegen falscher Präsentation nicht beachtet.
Einen Forschungsbericht zu erstellen ist deshlab keine leichte Aufgabe und erfordert viel Wissen, und Erfahrung. Er sollte einen logischen und einheitlichen Aufbau haben. Um den Studenten bei der Erstellung solcher Forschungsberichte zu helfen soll eine Schritt-für-Schritt-Erstellung solcher Forschungsberichte implementiert werden. Dabei wird der Student jede erforderliche Kategorie einzeln bearbeiten und zur nächsten weitergelitet. Die kategorien werden hier folgende sein:
* Titel
* Recherche
* Literaturverzeichnis
* Forschungsfrage
* Untersuchungskonzept
* Methodik
* Durchführung
* Auswertung

Es folgt eine Kurzbschreibung zu jeder Kategorie:
#### Titel
Hier wird der Titel des Forschungsberichtes festgelegt
#### Recherche
Hier wird der aktuelle Stand der Forschung zu dem gewählten Thema erfasst
#### Literaturverzeichnis
Hier werden alle Quellen aufgelistet die für die recherche gebraucht wurden
#### Forschungsfrage
Hier wird die zu bearbeitende Forschungsfrage definiert
#### Untersuchungskonzept
-
#### Methodik
Hier wird die Methodik beschrieben, mit der gearbeitet werden soll
#### Durchführung
Hier wird die Durchführung der Forschung/des Forschungsprojektes beschrieben
#### Auswertung
Hier werden die Ergebnisse der Forschung ausgwertet

## Ablagesysteme für Dateien

# Entwicklungsprozess
Nach der Konzeptionsphase und einer kurzen Einführung startete der Implementierungsprozess. Als erstes wurde die Interfaces erstellt um zu zeigen, was gemacht werden soll und um anderen die Möglichkeit zu bieten Anforderungen zu stellen.
Anschließend wurden im Frontend die Pages erstellt. Die "Startseite" zur Erstellung eines Research Reports finden man im Menü unter dem Punkt "Bericht". Von hieraus gelangt man zuerst auf eine Übersichtsseite.
Es existieren zum Research Report insgesamt 9 Pages. Für die Pages wurde jeweils eine JSP erstellt.Um das Design einheitlich und komfortabel zu gestalten wurde für die 8 Pages der Kategorien eine design CSS Datei erstellt die in Kombination mit Grid für einen optimalen Aufbau sorgen soll. Die Übersichtsseite hat eine eigene CSS erhalten.

#### Overview
Auf dieser Seite sollen fertige Research Reports und Feedbacks in Listenform angezeigt werden. (Wurde bisher nur als Placeholder eingeführt). Außerdem kann hier ein gesamter Report hochgeladen werden anstatt die Einzelschritte zur Erstellung zu gehen. 
* Seitenaufbau in create-overview.jsp
* Seitendesign in researchReportOverview.css
* Funktionalität in createReportOverview.js und researchReportUpload.js

![Overview](https://i.imgur.com/utZaLAS.png)

#### Titel to Auswertung

Bei den 8 Pages mit den jeweiligen Kategorien ist ein Editor wie im "EPortfolie" eingerichtet. Dabei handelt es sich um [InscrybMDE](https://github.com/Inscryb/inscryb-markdown-editor). Sobald der Button 

* Seitenaufbau in create-[Kategorie-Name].jsp
* Seitendesign in researchReport.css
* Funktionalität in createReportNavigation.js und researchReportUpload.js

![Titel](https://i.imgur.com/QrM9RGW.png)

#### File Upload

Der File-Upload wurde derzeit mit [Filepond](https://pqina.nl/filepond/) anstatt Owncloud gemacht. Dazu wurden in den jeweiligen JSPs die Skripte Importiert:
* href="https://unpkg.com/filepond/dist/filepond.css" rel="stylesheet" für das Design von Filepond
* src="https://unpkg.com/filepond/dist/filepond.js" für die Funktionalität von Filepond

<br>Und für das Plugin "Filepond Image Preview":

* href="https://unpkg.com/filepond-plugin-image-preview/dist/filepond-plugin-image-preview.css" rel="stylesheet" für das Design von Filepond Image Preview
* src="https://unpkg.com/filepond-plugin-image-preview/dist/filepond-plugin-image-preview.js"
für die Funktionalität von Filepond Image Preview

![Upload](https://i.imgur.com/F7QUIjC.png)

# Ausblick
Eine Übersichtsseite der Reports mit allen erstellten Reports des Studenten und seinen erhaltenen Feedbacks würde zur Übersicht beitragen. Außerdem muss der File-Upload angepasst werden. Dabei msus entweder das BE für Filepond angepasst werden oder falls ein Owncloudserver vorhanden ist muss dieseer Integriert werden.
