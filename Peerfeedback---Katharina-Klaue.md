# Peerfeedback

## Recherche

### Peerfeedback

Um den Lernprozess optimal zu unterstützen, wird Peerfeedback verwendet. Peerfeedback definiert die Beziehung von dem Feedbackgeber zum Feedbackempfänger. Feedbackgeber und -empfänger werden Peers genannt. Die Peers befinden bei ihrem Lernprozess sich auf einer ähnlichen Qualitätsstufe. Peers haben keine tutorielle Beziehungen und die Feedbacks werden nicht benotet. 
Peerfeedback stützt das selbstständige Lernen und den Umgang mit fremden Texten. Es fördert außerdem den Lernprozess und verbessert das Verständnis. 
Generell kann es schwierig sein, Feedback zu erhalten. Hier kann Peerfeedback kann ein gezieltes und schnelles Feedback ermöglichen. 
Peerfeedback kann auf verschiedene Art und Weise verwendet werden. Arten von Feedback wären mündlich, schriftlich, direkt, indirekt, persönlich oder anonym.  
Online Peerfeedback ist zeitnaher und meist individueller als „Offline“ Peerfeedback in einer gestützten Online-Lernumgebung. Online Peerfeedback ist gibt es meist in einer schriftlichen Form und kann neutraler sein als z.B. ein Face-to-Face Feedback. Außerdem gibt es dabei mehr und sogar bessere Möglichkeiten sein Feedback zu geben und zu empfangen. Auch kann eine Art Community mit seiner Gruppe aufzubauen (Blog, Chat etc.). 
Die Unterschiede von Peerfeedback und allgemeinen Feedback ist, das beim allgemeinen Feedback Feedbackgeber und Feedbackempfänger nicht den gleichen oder ähnlichen Lernprozess haben müssen. Zudem kann hier auch hierachieübergreifend Feedback gegeben werden und das Feedback kann benotet werden.
Unterschied zu Peer Assessment (nach Falchikov): 
Peer-Assessment ist definiert als die Bewertung/Benotung der Arbeit oder Leistung von Peers anhand von festgelegten Kriterien. Die beiden Begriffe Peer Feedback und Peer Assessment sind unterschiedlich zu betrachten, dass Peer-Feedback erfolgt in erster Linie über ausführliche Kommentare ohne formelle Noten/Bewertung, während Peer Assessment bewertend in Bezug auf Noten ist. (Falchikov, 2001)

### Feedback-Sandwich/Aufbau

Feedback können/ sollten einer Struktur und Regeln folgen. Hierbei gibt es unterschiedliche Stile. Generell kann der Aufbau wie folgt erfolgen:

1. 	Beginne das Feedback mit etwas Positiven
2. 	Äußere dein Feedback
3. 	Beende das Feedback mit etwas Positiven

Dieser Aufbau wird auch als Feedback-Sandwich bezeichnet.

* 	das hat mir gut gefallen, weil ...
*       das habe ich nicht verstanden, weil ...
* 	an diesem Punkt habe ich aufgehört zuzuhören, weil ...
* 	das könnte man besser machen, z. B. durch ...

Weitere Regeln für Feedback sind:

* 	Feedback soll den/die andere/n nicht analysieren, sondern Ihren subjektiven Eindruck verdeutlichen.
* 	Feedback sollte möglichst unmittelbar erfolgen.

Für das Feedback geben sollten folgende Regeln beachtet werden:

* 	Verwenden Sie konkrete Beschreibungen, nicht allgemeine Bewertungen
* 	Gutes Feedback folgt einer klaren Linie und ist sachlich korrekt
* 	Halten Sie das Feedback in verdaulichen „Portionen“. 
* 	Formulieren Sie in der Ich-Form und vermeiden Sie Du-Formulierungen
* 	Schlagen Sie, wenn möglich alternative Lösungen oder Ideen vor
* 	Feedback sollte auch und gerade positive Gefühle und Beobachtungen umfassen, nicht nur negative oder kritische Wahrnehmungen ansprechen

Für das Feedback nehmen sollten folgende Regeln beachtet werden:

* 	Feedback-Nehmer sollten das angenommene Feedback als Ergänzung ihrer Selbsteinschätzung sehen und als Austausch von neuen Aspekten
* 	Überprüfen Sie, was Sie als Feedback erhalten haben
* 	Sollten Aspekte eines Feedbacks unverständlich oder uneindeutig sein, sollten diese unmittelbar geklärt werden

## Peerfeedbacks im Projekt

Im Folgenden wird erklärt wie Peerfeedback in diesem Projekt umgesetzt wurde.
Die Peers sind die Teilnehmer eines Projekts. Innerhalb eines Projektes werden die Teilnehmer in Gruppen eingeteilt. Peers können nur innerhalb ihrer Gruppe Feedback geben und entgegennehmen. Wenn ein Gruppenteilnehmer ein Dokument hochgeladen hat, so kann ein Feedback darauf gegeben werden. 

Dokumente können mit folgenden Kategorien hochgeladen:

* 	Titel - Titel des Forschungsberichts
* 	Recherche - Stand der Forschung zu dem Thema 
* 	Literaturverzeichnis - Quellenverzeichnis
* 	Forschungsfrage - Ausarbeitung der Forschungsfrage
* 	Untersuchungskonzept - Beschreibung des Forschungsvorgangs
* 	Methodik - Beschreibung der Methode 
* 	Durchführung - Beschreibung der Durchführung des Forschungsprojektes 
* 	Auswertung - Auswertung der Ergebnisse der Forschung 

Jedes Gruppenmitglied sollte ein Feedback bekommen und geben.

### Prozess Feedback geben
In der Projekt-Übersicht der Studenten sind die hochgeladenen Beiträge zusehen. Hier kann auf einen Beitrag geklickt werden, um Feedback zu geben. Als erstes können Annotationen zu dem Dokument erstellt werden, darauf folgt dann die Eingabe und Absenden des Feedbacks. 

**Vor dem Start**

Bitte führen Sie „intellij“ als Administrator aus.
Bevor Sie die Applikation starten, befolgen Sie bitte diese Anweisungen:

1.	Vergewissern Sie sich, dass alle SQL-Skripte ausgeführt wurden
2.	Die Tabelle „users“, „projects“, „projectuser“, „groupuser“ sowie „peerfeedback“ sollten mit Testdaten gefüllt sein
3.	Verwenden Sie für den Login den User „testsudent1“
4.	Anmerkungen: Mit Strg+F5 refreshen bei möglichen auftretenden Fehlern

**Student-Übersicht**

Nach dem Login kommen Sie auf die Übersicht der Studenten. Dort sind Ihre Projekte gelistet. In dem Fall das Projekt „gemeinsamForschen“. Hier sehen Sie den Namen des Projektes, sowie die letzten Beiträge, hier dargestellt als „dummy“. Außerdem können Sie den Status des Projektes sehen, welcher sich im „Dossier Feedback“ befindet. 

![Student-Übersicht](https://github.com/juliandehne/fltrail/blob/peerfeedback/gemeinsamforschen/src/main/webapp/libs/img/studenten_uebersicht.png)

Klicken Sie auf den Projektnamen um zur Projekt-Übersicht zu gelangen.

Folgende Dateien werden dabei verwendet:

| Datei| Beschreibung |
|-------------|------------|
| overview-student.jsp | Zeigt das Fronend für die Student-Übersicht | 
| overview-student.js | Erzeugt die Projekte, in der Student eingetragen ist | 


**Projekt-Übersicht**

Sie befinden sich nun auf der Projekt-Übersicht-Seite. Hier sehen Sie die letzten Beiträge der Studenten innerhalb ihres Projekt. Neben den Beiträgen befindet sich ein Button „feedback“. Dieser erscheint nur bei den Beiträgen von Studenten, die auch mit Ihnen in einer Gruppe sind. Das heißt, hier Sie können nur denen Feedback geben. 

![Projekt-Übersicht](https://github.com/juliandehne/fltrail/blob/peerfeedback/gemeinsamforschen/src/main/webapp/libs/img/projekt_uebersicht.png)

Klicken Sie auf „feedback“.

Folgende Dateien werden dabei verwendet:

| Datei| Beschreibung |
|-------------|------------|
| student-project.jsp | Zeigt das Fronend für die Student-Übersicht | 
| student-project.js | Erzeugt die Beiträge der Studenten innerhalb des Projekts | 


**Annotation**

In diesem Abschnitt können Sie das Dokument lesen und Annotationen erstellen.
Klicken Sie auf „Weiter“.
Sehen Sie hierzu den Eintrag im Wiki zu Annotation.


**Peerfeedback**

Hier können Sie Ihr Feedback geben. 
Sie könne die Kategorie des Dokument, welches Sie feedbacken möchten und den Empfänger wählen. Darunter erscheint ein Editor, wo der Feedbackgeber sein Feedback eintragen 
Der Aufbau der Seite ist wie beim „EPortfolio“ eingerichtet. Bei der Erstellung des Editors für die Feedbackeingabe handelt es sich um IncrybMDE. 

![Ansicht für die Feedbackeingabe](https://github.com/juliandehne/fltrail/blob/peerfeedback/gemeinsamforschen/src/main/webapp/libs/img/givefeedback.png)
 
Schreiben Sie eine Nachricht in den Editor und klicken Sie auf „Senden“. 
Sobald Sie „Senden“ gedrückt haben, wird der eingegebene Text in die DB in der Tabelle „peerfeedback“ gespeichert.

Die Tabelle ist folgendermaßen aufgebaut:

* 	id – Enthält eine eindeutige ID für das Feedback
* 	timestamp – Enthält den Zeitstempel, wann das Feedback gesendet worden ist
* 	receiver – Enthält den Feedbackempfänger
* 	sender – Enthält den Feedbacksender
* 	text – Enthält den Feedback-Text
* 	category – Enthält die Kategorie des Dokuments zum Feedback
* 	filename – Enthält den Namen des Dokuments 

Während des ganzen Prozesses können Sie jederzeit zurückspringen. 

| Datei| Beschreibung |
|-------------|------------|
| give-feedback.jsp | Zeigt das Fronend für das Geben von Feedback | 
| give-feedback.js | Erzeugt den Editor, sendet Feedback | 

	
**Prozess Feedback entgegennehmen**

Um empfangene Feedbacks einzusehen, gibt es auf jeder Seite links oben ein Brief-Icon. Wird dieser geklickt, so gelangt man auf die Feedback Übersicht. 
Wird auf „Empfangen“ geklickt, so werden auf der linken Seite die Sender angezeigt. Wird auf einer der gelisteten Sender geklickt, dann erscheinen auf der rechten Seite die Feedback-Texte. 
Wird auf „Gesendet“ geklickt, so werden auf der linken Seite die Empfänger angezeigt. Wird auf einer der gelisteten Empfänger geklickt, dann erscheinen auch auf der rechten Seite die Feedback-Texte. 

![Übersicht über die Feedback-Nachrichten](https://github.com/juliandehne/fltrail/blob/peerfeedback/gemeinsamforschen/src/main/webapp/libs/img/viewfeedback_recieved.png)

| Datei| Beschreibung |
|-------------|------------|
|view-feedback.jsp | Zeigt das Fronend für die Feedback-Nachrichten | 
| view-feedback.js | Erzeugt Nachrichten mit Sender und Empfänger der Feedbacks |
| viewfeedback.css | Design der Seite |
 
	
**Peerfeedback-Möglichkeiten**

Das Peerfeedback ist in diesem Projekt umgesetzt worden und beinhaltet den Austausch von Peer zu Peer. Dennoch gibt es noch weitere Möglichkeiten des Modul Peerfeedback weiterzuentwickeln.  
Der Feedbackempfänger könnte noch den Feedbackgeber zu dem gegebenen Feedback ein Feedback geben. Dann bekommt der Feedbackgeber ebenfalls eine Rückmeldung und kann diese auch für sich nutzen. Damit könnte die Qualität der Feedbacks gesteigert werden. Dieses Feature war für dieses Projekt vorgesehen, konnte aber nicht umgesetzt werden. 
Auch könnten die Mitglieder einer Gruppe, Mitglieder einer anderen Gruppe Feedback geben.
Eine andere Möglichkeit wäre Peerfeedback mit Gamification zu verbinden. Hierbei könnten zum Beispiel Punkte für gegebene Feedbacks gesammelt werden oder durch Errungenschaften erreicht man höhere Level. 

