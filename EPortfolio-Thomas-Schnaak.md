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

![Bild](images/GF-Notes0.png "image_tooltip")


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
