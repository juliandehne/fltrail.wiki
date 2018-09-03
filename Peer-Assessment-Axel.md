## Assessment
Für die Benotung eines Projekts werden **3 Kompetenzgebiete** überprüft: Fachkompetenz, personale Kompetenz und die Kompetenz zum wissenschaftlichen Arbeiten. Für diese 3 Gebiete wurde sich hier entschieden, da dies Kernkompetenzen für wissenschaftliches Arbeitn in Hochschulen sind.

### Fachkompetenz
Möglichkeiten zur Überprüfung der Fachkompetenz ergeben sich aus Freitextaufgaben, Multiple Choice Tests, Erstellen von Gedankenexperimenten, Zuordnungsaufgaben, Berechnungen und Lückentexte. (Aufgabentypen sind dem Vorbild Moodles entnommen)
Eine optionale Zeitbegrenzung für die Tests ist derzeit nicht implementiert, wäre jedoch sinnvoll.
Das Absolvieren eines Tests zieht eine Benotung nach sich, in Ahnlehnung an das übliche Hochschulvorgehen.
Multiple Choice Tests wurden implementiert für eine schnelle maschinelle Vergleichbarkeit und für ein hohes Maß an Objektivität.
Die Quizzes werden mit 1 (vollständig richtig) oder 0 (nicht vollständig richtig) bewertet.

### personale Kompetenz
Der Trend in höherer Bildung ging von Wissenserwerb in speziellen Gebieten zu problembasierten Lernen mit professionellen Fähigkeiten, also Lernen im real-life Kontext. Dafür ist es nötig Individuen zur Selbstregulation, Autonomie, eigenständigen Denken und Kommunikativität zu erziehen. (The Use of Self-, Peer- and Co-assessment in Higher Education von F. Dochy, M. Segers, D. Slujsmans)
So wird in diesem Tool von den einzelnen Gruppenmitgliedern (Gruppenpeers) eines Projekts erfragt, wie stark die folgenden Kompetenzen auf einer Skala von 1(schwach bis gar nicht ausgeprägt) bis 5 (stark ausgeprägt) vorhanden sind: Verantwortungsbewusstsein, Anteil am Endergebnis, Kooperationsbereitschaft, Diskussionsfähigkeit, Selbstständigkeit.
Aus den Bewertungen der Gruppenpeers wird eine Zensur hergeleitet. Die Bewertung geschieht bestmöglich betrugssicher mittels einer der folgenden Methoden:
* maschinelles Lernen (Fachbereich Informatik) - Die Varianz aller möglichen Teilmengen unter Ausschluss eines Peers wird berechnet und bei einem Ergebnis größer der Standardabweichung zwischen allen Varianzen, wird der ausgeschlossene Peer als Cheater betrachtet.
* Metropolisalgorithmus (Fachbereich Physik) - Auf Grundlage einer Monte-Carlo-Simulation werden Datenpunkte, die sich in die bisherigen Datenpunkte eingliedern in den Datensatz aufgenommen und Datenpunkte, die nicht in einem bestimmten Abstand zur Häufung liegen, werden bei steigendem Abstand mit sinkender Wahrscheinlichkeit in die Datenmenge aufgenommen. Die nicht aufgenommenen Datenpunkte werden als Cheater betrachtet und jeder Punkt spiegelt den Durchschnitt der Peer-Einschätzungen wider.
* Median (Fachbereich Statistik) - Durch das Sortieren aller Bewertungen nach Größe des arithmetischen Mittels in einer Liste, wird das mittlere Element der Liste als Bewertung genutzt. Dieser Vorgang ist der am wenigsten betrugssichere von den hier beschriebenen, ist aber auch in sehr kleinen Datenmengen nutzbar.

Ohne Betrugsschutz ergibt sich die Zensur des workRatings als 6 minus Mittel der Einschätzungen.
Als Betrugsschutz wurde die Option des maschinellen Lernens und der Median implementiert. Der Metropolisalgorithmus bedarf einer großen Teilnahme von Studenten an der Bewertung ihrer Peers, was ich derzeit für unwahrscheinlich halte und daher keine Priorität darin setze diesen Lösungsansatz zu verfolgen.

Als Betrug werden dabei die „reprocity Effekte“ gesehen. „Reciprocity effects“ (Cheng, Warren 1997 + Pond, Ul-Haq, Wade 1995 + Williams 1992) sind 
1. hohes Rating für Freunde 
2. hohes rating für eigene Gruppe 
3. hohes Rating für Dominante Gruppenmitglieder 
4. hoher Profit von hoher Anstrengung eigener Gruppenmitglieder. 

Diese Effekte haben bei ausreichnd großer Teilnehmerzahl eine Auswirkung von etwa einem Prozent auf das Endergebnis, bei kleiner Teilnehmerzahl sind die Auswirkungen bis zu 33% groß. (Reciprocity as a Source of Bias in Multiple Peer Assessment of Group Work von Douglas Magin) 
Reprocity Effekte müssen für eine möglichst genaue Beurteilung des Studenten umgangen werden. Dafür wurde der Cheat-Cheacker geschrieben.
Der CheatCheacker basiert auf der Annahme, dass Betrugsversuche seltener geschehen als eine ordentliche Bewertung.
Der Cheatchecker (mit maschinellem Lernen) funktioniert so erst ab mindestens 3 Bewertungen damit die nicht ausgeschlossene Peers noch immer ein sinnvolles Mittel bilden können.

### Kompetenz zum wissenschaftlichen Arbeiten
Hier werden die Ausarbeitungen der Gruppe als Gesamtprodukt von wenigstens einer anderen Gruppe bewertet. Um Jedem Studenten wenigstens eine solche Bewertung in Aufgabe zu stellen, werden die GruppenIDs des Projekts ausgelesen. Die Gruppe, die nach der des Studenten ausgelesen wird, wird vom Studenten bewertet. Sollte der Student in der letzten Gruppe sein, die ausgelesen wurde, wird die erste Gruppe gewählt.
Das arithmetische Mittel aus den Zensuren von Fachwissen (Quizzes), personaler Kompetenz(Bewertung der Gruppenpeers) und der Fähigkeit zum wissenschaftlichem Arbeiten (Bewertung des Projekts von Projektpeers) ergibt eine vollständige Zensur.