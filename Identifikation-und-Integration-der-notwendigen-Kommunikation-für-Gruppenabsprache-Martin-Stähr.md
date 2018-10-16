# Identifikation und Integration der notwendigen Kommunikation für Gruppenabsprache

## Recherche

Um einen Einblick in die benötigten Komponenten zu erhalten, wurde sich zuerst auf die Kommunikationtheorie konzentriert. Dabei sind folgende Ergebnisse entstanden:
Es gibt mehrere Definitionen von Kommunikation in der Kommunikationstheorie. Dabei beschreibt die folgende den Versuch des Sprechers den Zuhörenden in die eigene Welt einzuführen:

"Kommunikationen sind Sozialhandlungen, bei denen Sprecher/innen die Hörer/innen durch Äußerungen anleiten, in der Welt ihrer Denkens und Empfinden Vorstellungen zu haben, die den mitzuteilenden Vorstellungen der Sprecher/innen möglichst ähneln." [Her18](#Her18)

Kommunikation ist ebenso durch spezifische Eigenschaften geprägt:

- Gesprächspartner: Kommunikation findet zwischen mindestens zwei Personen statt.

- Intention: Eine Konversation wird meist begonnen um ein bestimmtes Ziel zu erreichen.

- Verständnisproblematik: Da die Teilnehmer an einem Gespräch nicht immer über das Vorwissen der anderen Teilnehmer wissen, kann es während einer Konversation zu Verständnisproblemen kommen. Dabei denken die Parteien, dass sie vom gleichen Sprechen,  meinen jedoch andere Dinge.

- Medium: Um Kommunikation ausführen zu können, bedarf es immer eines Mediums. Dies kann zum Beispiel Schrift oder die Stimme sein.

- nonverbale Kommunikation: Während eines Gesprächs werden auch Informationen nonverbal übertragen zum Beispiel über die Gestik oder Mimik, aber auch über die Formulierung der Sätze oder die Betonung. Ein Beispiel hierfür wäre Ironie oder Sarkasmus. Dieser funktioniert meist nonverbal. Auch dort kann es wieder zu Verständnisproblemen kommen, falls einer der Teilnehmer die Ironie beziehungsweise den Sarkasmus nicht erkennt.

Es existieren außerdem verschiedene Kommunikationsformen:

- synchrone Kommunikation: Chat, VoIP, Videokonferenz
- asynchrone Kommunikation: Mail, Forum, News, Blog

Um entscheiden zu können, welche der oben genannten Kommunkationsarten benötigt werden, spielt das Media-Richness-Modell von Reichwald ([Kie08](#Kie08)) eine Rolle.

![Imgur](https://i.imgur.com/VqSm1fj.jpg)

Diese Grafik zeigt, dass Kommunikation verschiedene Stufen von Komplexität haben kann. Um erfolgreich kommunizieren zu können, werden verschiedene Kommunikationsarten benötigt. So hat zum Beispiel das Übermitteln von Informationen eine geringe Komplexität und kann mithilfe eines Computergenerierten Briefes bearbeitet werden. Eine Gruppendiskussion benötigt mit einer höheren Komplexität eine Online-/Video- oder Telefonkonferenz oder sogar Face-to-Face Konversation. Daher ist es notwendig verschiedene Kommunikationsmöglichkeiten zu implementieren.

## Relevante Kommunikationsmöglichkeiten

Mehrere Kommunikationsmöglichkeiten werden in diesem Abschnitt behandelt.

### Chat

Ein Chat ermöglicht schnelle Kommunikation, da dieser auf fast jedem Endgerät funktioniert und somit die Personen oft schnell erreichbar sind. Weiterhin ist eine direkt und persönliche Konversationsmöglichkeit. Ein Problem eines Chats ist die Schnelllebigkeit. Dadurch werden im Chat getroffene Entscheidungen oft vergessen und es ist nicht gut geeignet um Informationen lange zu erhalten.

### Forum

Um Informationen durchsuchbar und langlebiger erhalten zu können, werden oft Foren genutzt. Dies ermöglicht die Trennung von Gesprächen nach Themen wie auf der Abbildung zu sehen ist. Außerdem wird jedes Unterthema durch eine Überschrift zusammengefasst. Außerdem sind die Nachrichten der Gesprächsteilnehmer standardmäßig von der ältesten zur neusten Nachricht chronologisch geordnet. So kann der Nutzer dem Gespräch folgen, egal zu welchem Zeitpunkt er die Konversation liest. Innerhalb eines Chats können zwar verschiedene Räume für Themen eröffnet werden, jedoch wird dort immer zur neusten Nachricht gescrollt, wodurch ein Nutzer nicht das ganze Gespräch nachvollziehen kann. Dafür muss der Nutzer extra zurückscrollen. Werden jedoch innerhalb dieses Chatraums mehrere Konversationsstränge begonnen, ist es oft schwierig eine komplette Konversation nachzuvollziehen.

![Imgur](https://i.imgur.com/SAGBShg.png)

### Sprach-Chat

Ein Sprach-Chat kann innerhalb des Media Richness Models mit einem Telefonat gleichgesetzt werden. Dabei können zwei oder mehr Leute an einem Gespräch teilnehmen. Der Vorteil an einer Sprach-Chat-Software ist, dass ein Chat zum Teilen von Links und Dateien enthalten ist. Dadurch können die zu besprechenden Inhalte unter den Teilnehmern verteilt werden. Außerdem können innerhalb eines Gesprächs weniger Missverständnisse auftreten als bei geschriebenen Texten. Ein Nachteil ist, dass es schwieriger ist ein Sprach-Chat effizient und durchsuchbar zu archivieren.

## Existierende Lösungen

Es gibt für die oben genannten relevanten Kommunikationsmöglichkeiten verschiedene existierende Lösungen. Bei diesen existierenden Lösungen wurden unter anderem danach ausgewählt, wie lange sie bereits existieren und ob eine API existiert. Die API wird benötigt um Funktionen innerhalb der zu entwickelnden Software mit der vorhandenen Kommunikationssoftware zu verbinden um zum Beispiel Forenbeiträge zu erstellen oder abzurufen.

### Text-, Sprach- und Videochat

Ein mögliches Programm, welches alle genannten Chat-Arten integriert, ist Slack. Es hat sowohl eine Text-, Sprach- und Videofunktion. Es wird von allen gängigen Betriebssystemen und mobilen Endgeräten unterstützt und es existiert eine API zur einfachen Verknüpfung mit der zu entwickelnden Software. Der einzige Nachteil ist, dass es nicht selber gehostet werden kann und somit die Daten auf Drittanbieter-Servern existieren. Außerdem ist Slack nicht Open Source. Somit ist es nicht möglich eigene neue Features zu implementieren. Eine Alternative ist [Rocket.Chat](https://rocket.chat/). Diese Software ist sowohl Open Source als auch auf eigenen Server bereitstellbar. Das heißt, dass Daten nicht auf Drittanbieter-Servern gespeichert werden. Außerdem ist Rocket.Chat ebenfalls mit allen gängigen Browsern und Betriebssystemen via Desktop Clients kompatibel. Es existiert weiterhin eine Android- als auch iOS-App.

### Foren

Mögliche Foren sind: Vanilla Forums und phpBB. PhpBB hat den Vorteil, dass es schon einige Jahre in Entwicklung ist und somit als Stable gesehen werden kann. Es hat jedoch den Nachteil, dass es keine eigene API hat, welche selber entwickelt werden müsste. Vanilla Forums hingegen hat eine weitreichende API, welche die Integration vereinfacht.

## Architektur

Eine mögliche Architektur wird durch folgendes Bild geschrieben:

![Imgur](https://i.imgur.com/2bvsdkF.jpg)

Dabei existieren drei voneinander unabhängige Services. Der Rocket.Chat Service stellt dabei den Text-, Audio- und Videochat bereit und nutzt seine eigene Mongo-Datenbank. Der Vanilla Forum Service kann seine eigene Datenbank haben, kann jedoch auch in die gleiche Datenbank schreiben, wie die zu entwickelnde Applikation, wenn gewünscht. Die Entkopplung der drei Services bietet gleichzeitig die Möglichkeit der späteren einzelnen Skalierung, falls die Anzahl der Nutzer eine gewisse Höhe erreicht, welche nicht mehr von einem Server bewältigt werden kann.

## Entwicklung

In diesem Abschnitt wird der Entwicklungsprozess beschrieben. Das minimale Ziel wurde auf die Integration von Rocket.Chat sowie einer Benachrichtigungsfunktion via E-Mail in die Software festgelegt. Alle entwickelten Features befinden sich gesammelt im Pull-Request [#87](https://github.com/juliandehne/fltrail/pull/87).

Die von Rocket.Chat bereitgestellte [Dokumentation](https://rocket.chat/docs/developer-guides/) waren größtenteils korrekt und die Anfragen an die API waren gut beschrieben. Es gibt aber teilweise Probleme, da sich bei Fehlern die API inkonsistent verhält. Ein Beispiel wäre dafür, dass nicht alle APIs das Feld `success=[true|false]` auch bei Fehlern verwenden, sondern zu einem anderen Feld mit dem Namen `status="error"` wechseln. Das macht das Abfangen von Fehlern schwieriger während der Entwicklung, da manuell geprüft werden muss, welche Felder im Fehlerfall verfügbar sind. Außerdem sind Fehlerantworten sowie mögliche Fehlerrückgaben nicht in der API beschrieben. Die Entwicklung fand dabei eher im Backend, also innerhalb der API, statt und ist in andere Funktionen wie zum Beispiel die Registrierung eines Nutzers integriert. Der folgende Part wurde aus dem PullRequest entnommen, da er die entwickelten Funktionen und Schnittstellen beschreibt.

### Rocket.Chat Integration

- `register(User user)`: Registrieren eines Nutzers bei Rocket.Chat. Ein Nutzer wird automatisch mit dem gleichen Passwort und der gleichen E-Mail-Adresse bei Rocket.Chat registriert wie bei fltrail.

- `login(User user)`: Login eines Nutzers in die API von RocketChat

- `createChatRoom(Group group, boolean readOnly)`: Erstellen eines Chatrooms und hinzufügen der Gruppenmitglieder als Teilnehmer des Chats. Der Name des ChatRooms setzt sich dabei aus `ProjectId-GroupId` zusammen.

- `createEmptyChatRoom(String name, boolean readOnly)`: Erstellen eines Chatrooms ohne Teilnehmer

- `deleteChatRoom(String roomId)`: Löschen eines Chatrooms

- `addUserToChatRoom(User user, String roomId)`: Hinzufügen eines Nutzers zu einem bestehenden Chatroom

- `removeUserFromChatRoom(User user, String roomId)`: Löschen eines Users von einem Chatroom

- `getChatRoomName(String roomId)`: Erhalten eines ChatRoomnamens

- `getChatRoomLink(String userToken, String projectId)`: Gibt den kompletten Link zu einem Chatroom im Embedded Modus zurück um ihn auf einer Website einzubinden.

Diese Funktionen befinden sich in der Klasse `CommunicationService`. Es existiert weiterhin eine API Schnittstelle um einen Chatraum zu erstellen, dessen Informationen abzurufen und einen Nutzer aus einem Chatraum zu entfernen oder ihn zu einem Chatraum hinzuzufügen. Jedoch werden diese Endpunkte nicht genutzt, da die Integration innerhalb Javas stattfindet.

### E-Mail-Benachrichtigungen

Folgende Methoden wurden zur Nutzung von E-Mail-Benachrichtigungen implementiert.

- `sendSingleMessage(EmailMessage email, User user)`: Sendet eine E-Mail mit dem Inhalt der Email an den User

- `informAboutMissingTasks(Map<StudentIdentifier, ConstraintsMessages> tasks, Project project)`: Sendet die jeweiligen vergessenen Tasks per Email an den User

- `sendMessageToUsers(Project project, EMailMessage eMailMessage)`: Sendet eine E-Mail-Message an alle Nuzter innerhalb eines Projekts

## Ergebnisse auf Website

Um das Chat-Fenster integrieren zu können, wurde die Klasse `ChatWindow` implementiert. Dies ist eine Tag Library, welche mithilfe des Projektname und des Tokens des Nutzers die Funktion `getChatRoomLink(String userToken, String projectId)` des `CommunicationServices` nutzt und den zurückgegebenen Link in ein iFrame integriert. So wird das Chat-Fenster auf der Website angezeigt.

![Imgur](https://i.imgur.com/3MkJaFe.png)

## Weitere zielunabhängige Implementationen

### Dependency Injection

Um Objekte wiederverwenden innerhalb des Projekts nur einmal zu erzeugen und immer wiederverwenden zu können, wurde Dependency Injection in das Projekt eingeführt. Damit ist es möglich sicherzustellen, dass die Objekte von Services erstellt und bereitgestellt sind, ohne, dass sich der Entwickler darum kümmern muss. Es muss eine Klasse nur mit `@ManagedBean` markiert werden um eine Abhängigkeit zu injizieren. Dazu muss die Klasse, die injiziert werden soll, mit `@ManagedBean` und `@Resource` annotiert sein. Außerdem muss eine Eintragung in `GFApplicationBinder` vorgenommen werden um festzulegen an welche Klasse zum Beispiel Interfaces gebunden werden sollen. Nun muss eine Klassenvariable mit der Annotation `@Inject` versehen werden um diese zu injizieren. Eine weitere Möglichkeit ist die Injektion über den Konstruktor. Dabei wird an den Konstruktor, welcher alle Klassenvariablen als Argumente beinhaltet, die Annotation `@Inject` hinzugefügt.

### Testdatenbank im Arbeitsspeicher

Um Unit-Tests mithilfe einer Testdatenbank erstellen zu können, wurde eine Testdatenbank implementiert, welche nur innerhalb des Arbeitsspeichers für einen Test besteht. Um diese zu nutzen wird statt `MysqlConnect` `InMemoryMysqlConnect` verwendet. Dies erstellt eine Testdatenbank im Arbeitsspeicher aus dem Skript `fltrail.sql`.

## Ausblick

Man könnte die API von Rocket.Chat weiterhin nutzen um Analysen über das Antwortverhalten der Studenten zu erfahren. Beispiele hierfür wären:

- durchschnittliche Antwortzeit innerhalb eines Gesprächs

- durchschnitte Antwortzeit zu Beginn eines Gesprächs

- Anzahl geschriebener Nachrichten um Problem abzuschließen

- Onlinezeiten

- Beteiligung an Besprechungen innerhalb der Gruppe

- Nutzung des Chats allgemein

Dies könnte die Gruppenzuordnung von Nutzern in Folgeprojekten beeinflussen, indem man Personen mit gleichen oder ähnlichen Kommunikationsmustern einer Gruppe zuordnet. Außerdem wäre es möglich eine Entwicklung der Kommunikation grafisch für jeden Nutzer darzustellen und eventuell in die Benotung einfließen zu lassen. Eine weitere Möglichkeit wäre das Erkennen von Problemen innerhalb von Gruppen. Sollte sich ein Gruppenmitglied über die fehlende Kommunikation eines anderen Gruppenmitglieds beschweren, könnte man dieses Daten als Anhaltspunkt heranziehen. Weiterhin wäre es möglich Rocket.Chat auch für News zu nutzen, indem man schreibgeschützte Kanäle erstellt, welche vom Nutzer nur gelesen werden können. Diese informieren dann über die neusten Aktivitäten innerhalb eines Projektes. Auch die Integration des Sprach- und Videochats in die Software wäre denkbar.

## Literatur

<a name="Her18"></a> [Her18]Herrmann, Thomas. (2018). Die Bedeutung menschlicher Kommunikation für die Kooperation und für die Gestaltung computerunterstützter Gruppenarbeit.

<a name="Kie08"></a> [Kie08] Kielholz, Annette. Online-Kommunikation: Die Psychologie Der Neuen Medien Für Die Berufspraxis. Springer, 2008.

