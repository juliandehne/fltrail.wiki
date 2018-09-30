# Einleitung
"Der Forschungsbericht ist ein Forschungsdokument, das grundlegende Aspekte des Forschungsprojekts enthält"

# Recherche

## Research Report

Forschungsergebnisse werden oft in schriftlicher Form präsentiert. Häufig hängt der praktische Nutzen solcher Forschungsarbeiten von ihrer Präsentation ab. Dabei ist ein Forschungsbericht (Research Report) ein schriftliches Dokument, das Schlüsselaspekte des Forschungsprojektes enthält. Der Forschungsbericht ist ein Medium, um die Forschungsergebnisse von Forschungsprojekten mit anderen Menschen in der Wissenschaft zu teilen. Außerdem ist er eine gute Möglichkeit, Forschungsergebnisse für zukünftige Referenzen zu erhalten. Jedoch werden Forschungsergebnisse schnell wegen falscher Präsentation nicht beachtet.
Einen Forschungsbericht zu erstellen, ist deshalb keine leichte Aufgabe und erfordert viel Wissen und Erfahrung. Er sollte einen logischen und einheitlichen Aufbau haben. Um den Studenten bei der Erstellung solcher Forschungsberichte zu helfen, soll eine Schritt-für-Schritt-Erstellung solcher Forschungsberichte implementiert werden. Dabei wird der Student jede erforderliche Kategorie einzeln bearbeiten und zur nächsten weitergeleitet. Die Kategorien werden hier folgende sein:
* Titel - Festlegung des Titels des Forschungsberichtes
* Recherche - Erfassung des aktuellen Forschungsstands
* Literaturverzeichnis - Auflistung aller verwendeten Quellen
* Forschungsfrage - Definition der bearbeitenden Forschungsfrage
* Untersuchungskonzept
* Methodik - Beschreibung der angewandten Methodik
* Durchführung - Beschreibung der Durchführung der Forschung/des Forschungsprojektes
* Auswertung  - Auswertung der Forschungsergebnisse 


## Ablagesysteme für Dateien
Um die einzelnen Daten zu speichern, wird ein Ablagesystem benötigt. Da stellt sich die Frage, welches sich am besten eignet.
### Datenbank vs. Cloud
Um zu entscheiden, welche der Möglichkeiten sich besser eignet, müssen erst einmal beide Optionen betrachtet werden.
#### Datenbank
Bei einer DB bestehen Relationen zwischen den Daten, so existieren keine losen Daten. DBs eignen sich sehr gut für Webanwendungen, wie sie hier geplant sind, da sie sehr leicht zu nutzen und administrieren sind. Außerdem bieten sie eine hohe Sicherheit. Nachteil hierbei ist allerdings einerseits die Umwandlung in BLOBs: Bei kleinen Daten ist dies kein Problem, sollten jedoch Dateien wie Bilder, Präsentationen oder PDFs hinterlegt werden, müssen diese erst umgewandelt und beim Zugriff wieder hergestellt werden. Dabei kommt auch der zweite Nachteil zum Vorschein: DBs können durch diese Umwandlung sehr Memory intensiv sein.  
So eignet sich eine DB gut, wenn die Nutzeranzahl kleiner bleibt oder die Daten nicht eng gekoppelt sein müssen, auch sollten wenig Multimediadateien benötigt werden.
#### Cloud
Ein Vorteil einer Cloudlösung ist eine leichte Nutzung. Dazu kommt die entfallende Umwandlung in BLOBs. So bleiben alle Dateien im Ursprungsformat erhalten und eine bessere Performance wird erzielt. Dafür ist die Sicherheit viel geringer als bei einer DB. Insbesondere OwnCloud bietet eine umfangreiche [API](https://doc.owncloud.org/server/10.0/developer_manual/core/ocs-capabilities.html) an, die bei der Implementierung hilft.  
So sollte eine Cloud bei großen Dateien und/oder bei vielen Multimediadateien genutzt werden.
#### Ablage-Kombination
Daraus ergibt sich eine Kombinationslösung für die hier zu entwickelnde Webanwendung. Nutzerdaten wie Name, Passwort und Mailadressen sollten in eine DB gespeichert werden, da diese wenig Speicher benötigen, gekoppelt sind und in der DB sicherer hinterlegt werden können.  
Für Multimediadateien wie die Forschungsberichte als Txt/PDF oder Bilddateien für die Reports und Profile sollte eine Cloudlösung genutzt werden. Hierbei ist [ownCloud](https://owncloud.org/) zu empfehlen.

# Entwicklungsprozess
Nach der Konzeptionsphase und einer kurzen Einführung startete der Implementierungsprozess. Als erstes wurden die Interfaces erstellt, um zu zeigen, was gemacht werden soll und um anderen die Möglichkeit zu bieten, Anforderungen zu stellen.
Anschließend wurden im Frontend die Pages erstellt. Die "Startseite" zur Erstellung eines Research Reports finden man im Menü unter dem Punkt "Bericht". Von hier aus gelangt man zuerst auf eine Übersichtsseite.
Es existieren zum Research Report insgesamt 9 Pages. Für die Pages wurde jeweils eine JSP erstellt. Um das Design einheitlich und komfortabel zu gestalten, wurde für die 8 Pages der Kategorien eine Design-CSS-Datei erstellt, die in Kombination mit Grid für einen optimalen Aufbau sorgen soll. Die Übersichtsseite hat eine eigene CSS erhalten.
Alle Dateien des FE sind in "../webapp/researchReport" und im BE unter  "../modules/researchreport" zu finden.

#### Overview
Auf dieser Seite sollen fertige Research Reports und Feedbacks in Listenform angezeigt werden (wurde bisher nur als Placeholder eingeführt). Außerdem kann hier ein gesamter Report hochgeladen werden anstatt die Einzelschritte zur Erstellung zu gehen. 
* Seitenaufbau in create-overview.jsp
* Seitendesign in researchReportOverview.css
* Funktionalität in createReportOverview.js und researchReportUpload.js

![Overview](https://i.imgur.com/utZaLAS.png)

#### Titel to Auswertung

Bei den 8 Pages mit den jeweiligen Kategorien ist ein Editor wie im "EPortfolie" eingerichtet. Dabei handelt es sich um [InscrybMDE](https://github.com/Inscryb/inscryb-markdown-editor). Sobald der Button "Speichern & weiter" gedrückt wird, wird der aktuelle Text, der im Editor steht, in der DB gespeichert und nicht wie erst vorgesehen in der Cloud. Dabei wird in die DB in die Tabelle "researchReport" ein neuer Eintrag geschrieben. Diese Tabelle hat die Spalten:
* ID - Id des jeweiligen Eintrages - Fortlaufend
* groupId - Id der Gruppe des Authors des jeweiligen Eintrages, sodass je Gruppe gespeichert wird und nur einer je Gruppe einen Entrag erstellen muss, aber alle Mitglieder es können
* projectId - Id des Projektes, für den der Eintrag gemacht wurde
* content - Hier wird der Editorinhalt als String abgelegt
* category - Hier wird die Kategorie des Textes hinterlegt aus [TITEL, RECHERCHE, LITERATURVERZEICHNIS, FORSCHUNGSFRAGE, UNTERSUCHUNGSKONZEPT, METHODIK, DURCHFUEHRUNG, AUSWERTUNG] - BSP: Wenn bei "Titel erstellen" speichern gedrückt wird, hat der Eintrag die Kategorie "TITEL"

Weitere Dateien im FE:
* Seitenaufbau in create-[Kategorie-Name].jsp
* Seitendesign in researchReport.css
* Funktionalität in createReportNavigation.js und researchReportUpload.js

![Titel](https://i.imgur.com/QrM9RGW.png)

Im unteren Bereich dieser 8 Pages befindet sich ein "Progress Bar". Hier wird die Reihenfolge der 8 Einzelschritte/Kategorien angezeigt. Der aktuelle Schritt ist dabei in grüner Schrift kenntlich gemacht. Falls der Student Schritte überspringen möchte oder zu einem bestimmten Schritt zurück möchte, kann er in diesem Progress Bar auf eine Kategorie drücken und gelangt sofort dort zur Bearbeitung.  
ACHTUNG: Bei der Navigation in dem Progress Bar werden keine Editorinhalte gespeichert!!!  
Im BE in ResearchReportView.js ist festgehalten, wohin nach dem Speichern und Zurück-Button weitergeleitet werden soll. So entfallen Codewiederholungen im FE:

        switch (category) {
            case TITEL:
                locationLink = forward ? "create-research.jsp" : "create-title.jsp";
                break;
            case RECHERCHE:
                locationLink = forward ? "create-bibliography.jsp" : "create-research.jsp";
                break;
            case LITERATURVERZEICHNIS:
                locationLink = forward ? "create-question.jsp" : "create-bibliography.jsp";
                break;
            case FORSCHUNGSFRAGE:
                locationLink = forward ? "create-concept.jsp" : "create-question.jsp";
                break;
            case UNTERSUCHUNGSKONZEPT:
                locationLink = forward ? "create-method.jsp" : "create-concept.jsp";
                break;
            case METHODIK:
                locationLink = forward ? "create-process-description.jsp" : "create-method.jsp";
                break;
            case DURCHFUEHRUNG:
                locationLink = forward ? "create-evaluation.jsp" : "create-process-description.jsp";
                break;
            case AUSWERTUNG:
                locationLink = forward ? "create-overview.jsp" : "create-evaluation.jsp";
                break;
            default:
                locationLink = "create-overview.jsp";
                log.error("Wrong category for locationlink. Acutal category was: {}", category.name());
        }
        return new URI("../researchReport/" + locationLink + "?token=" + student + "&projectId=" + project);
    }



#### File Upload

Der File-Upload wurde derzeit mit [Filepond](https://pqina.nl/filepond/) anstatt Owncloud gemacht. Dazu wurden in den jeweiligen JSPs die Skripte importiert:
* href="https://unpkg.com/filepond/dist/filepond.css" rel="stylesheet" für das Design von Filepond
* src="https://unpkg.com/filepond/dist/filepond.js" für die Funktionalität von Filepond

<br>Und für das Plugin "Filepond Image Preview":

* href="https://unpkg.com/filepond-plugin-image-preview/dist/filepond-plugin-image-preview.css" rel="stylesheet" für das Design von Filepond Image Preview
* src="https://unpkg.com/filepond-plugin-image-preview/dist/filepond-plugin-image-preview.js"
für die Funktionalität von Filepond Image Preview

In der researchReportUpload.js werden die Konfigurationen für den Serverpfad und die Plugins hinterlegt.

![Upload](https://i.imgur.com/F7QUIjC.png)

# Ausblick
Eine Übersichtsseite der Reports mit allen erstellten Reports des Studenten und seinen erhaltenen Feedbacks würde zur Übersicht beitragen. Außerdem muss der File-Upload angepasst werden. Dabei muss entweder das BE für Filepond angepasst werden oder - falls ein Owncloudserver vorhanden ist - muss dieser integriert werden.
