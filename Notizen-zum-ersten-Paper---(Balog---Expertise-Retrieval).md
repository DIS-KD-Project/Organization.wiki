# Expertise Retrieval - By Krisztian Balog, Yi Fang, Maarten de Rijke, Pavel Serdyukov and Luo Si

## Kapitel 2

#### Expertise Retrieval vs. Expertise Seeking
 
Das Ziel des Expertise Retrieval ist es, Menschen mit Fachgebieten zu verbinden und umgekehrt. Es Identifiziert gute thematische Übereinstimmungen zwischen einem Bedarf an Fachwissen und dem Inhalt von Dokumenten der Experten dieses Fachwissens.
 
Im Gegensatz dazu befasst sich das Expertise Seeking mit dem Problem der Verknüpfung von Menschen mit Fachgebieten aus einer menschenzentrierten Perspektive. Es untersucht, wie Menschen im Zusammenhang mit einer bestimmten Aufgabe nach Fachwissen suchen.
 
Beide Ansätze können kombiniert werden.
 
 
#### Early Work
 
Die ersten Ansätze des Knowledge managements konzentrierten sich vor allem darauf, wie man unterschiedliche Datenbanken der Organisation in einem Data Warehouse vereinheitlichen kann, das sich leicht durchsuchen lässt.
Diese frühen Systeme stützten sich oft darauf, dass die Mitarbeiter ihre Fähigkeiten manuell anhand einer vordefinierten Menge von Schlüsselwörtern beurteilten.
 
Es mussten intelligentere Systeme gefunden werden.
 
 
#### Expertise Retrieval in Information Retrieval
 
Aufgrund der Einschränkungen der ersten Systeme (z.B. die Konzentration auf bestimmte Dokumenttypen) wurden Systeme entwickelt, die die Suche nach allen Arten von Fachwissen in einer Organisation ermöglichen.
Das System baute Darstellungen jedes Expertenkandidaten auf, indem es alle Dokumente innerhalb der Organisation, die mit dieser Person in Verbindung stehen, miteinander verknüpfte. Bei der Suche wurde diese Repräsentation abgeglichen und in eine Reihenfolge gebracht (Ähnlichkeit der Darstellung mit der Abfrage).
 
Auf der Grundlage dieses Systems wurde im Rahmen Text Retrieval Conference (TREC) eine Expertenbefragung gestartet.
Es gab 2 Ansätze für das System: 
1.	Candidate-based: Experten werden Repräsentiert, Anfrage Ad-hoc-retrieval; 
2.	Document-based: erst Dokumente finden, die für das Thema relevant sind und dann die mit diesen Dokumenten verbundenen Experten ausfindig machen
 
Ansatz 2 im Allgemeinen wirksamer ist als Ansatz 1
 
Beide Ansätze können Verbessert werden:
* 	Schätzen von Assoziation auf Ebene von Absätzen oder Ausschnitten (anstatt auf Dokumentenebene erfassen)
* 	Verwendung von hierarchischem, organisatorischem und thematischem Kontext und Struktur
* 	Verwendung von priors und Dokumentenstrukturen
 
 
#### Related Topics and Tasks
 
* 	Enterprise document search: 
* 	Bei der Expertensuche wird eine Liste von Namen zurückgegeben
* 	Finding similar experts:
* 	“find similar pages”
* 	Expert finding in social networks
* 	Learning to rank (L2R)
* 	Entity retrieval
* 	Web people search
* 	Expertise matching:
* * 	Wie finden wir angesichts einer Aufgabe oder mehrerer Aufgaben ein Expertenteam, das die Aufgabe(n) erfüllt? Z.b.: inhaltsbezogene Rankings von Experten und Themen mit Einschränkungen wie Vielfalt, Arbeitsbelastung usw.


## Kapitel 5

### Kapitel 5 - 5.3

Zwei Methoden um sogenannte "candidate Experts" zu repräsentieren:
* Profil-basierte Methoden:
* Textliche Repräsentation der Person

 
Normalerweise wird als Beweis von Expertise angesehen, wenn Koexistenz Informationen der Person gemeinsam mit Abfrage Worten im gleichen Kontext erwähnt werden. Dieser Kontext ist meist das Dokument selbst. Deshalb werden all die Inhalte des Dokuments als Fachwissen des Expertenkandidaten angesehen. 
 
-> Diese Annahme funktioniert zwar gut, wenn der Expertenkandidat der (alleinige) Autor des Dokuments ist, kommt aber ins Schwanken, wenn dies nicht der Fall ist.
 
-> Es ist besser die Nähe von Expertenkandidat und Termen zu betrachten
-> Je näher Kandidat an Term ist, desto eher ist Term mit seinem Fachwissen verbunden
 
 
Im organisatorischen Umfeld können sich Teile des Wissens und der Fähigkeiten vom Umfeld/der Umgebung ableiten. (zum Beispiel Kollegen oder im weiteren Sinne die Organisation)
 
-> Man kann auch soziale Verbindungen zwischen den Personen einbeziehen und untersuchen
 
 
Je höher die Verbindung zwischen Person und Topic, desto höher die Wahrscheinlichkeit, dass er sich im Topic auskennt
Es gibt viele Modelle, um die Verbindung zwischen Kandidaten und Topic zu finden:

* Generative probabilistische Modelle: schätzen die Verbindung von Kandidat und Topics anhand der Wahrscheinlichkeit, dass ein bestimmtes Topic von einem gegebenen Kandidaten erstellt wurde (oder andersrum, dass ein auf der Abfrage basierendes Wahrscheinlichkeitsmodell den Kandidaten generiert (Kandidaten Generations Modell)
* Diskriminierendes Modell: hält die Verbindung zwischen Kandidaten und Topic fest, in dem es die binärbedingte Wahrscheinlichkeit ausrechnet, ob ein Kandidat-Topic-Paar relevant ist
* Voting Models: generiert Verbindungen, in dem es erlaubt, dass Dokumente, welche für eine query geranked wurden, für Expertenkandidaten mit Hilfe von verschiedenen Gewichtsschemata zu voten
* Graph-based models: erstellen einen Fachwissensgraph, welcher Dokumente, Kandidaten und verschieden Beziehungen enthält. 
* Author-topic-models: Modellieren Menschen als eine Verteilung latenter Variablen, die mit Topics Korrespondieren 
 
 
 
 
#### Generative  probabilistic Models:
Berühmte Methode, da sie eine gute empirische Performance haben und ihrem Potenzial verschiedene Erweiterungen transparent einzubauen.
Expertenkandidaten werden anhand der Wahrscheinlichkeit P(e|q), der Wahrscheinlichkeit, dass eine Person e ein Experte in der Abfrage q ist, gerankedEs gibt zwei Wege diese Wahrscheinlichkeit zu errechnen:
1. Durch direkte Berechnung, d.h., dass der Kandidat mithilfe eines probabilistischen (Wahrscheinlichkeit berücksichtigenden) Modells, welches auf dem Abfragetopic basiert, generiert wird. 
-> werden als candidate generation models bezeichnet
 
Berechnen die Wahrscheinlichkeit, dass Kandidat e von dem Model (welches von der query q ausgehend geschätzt wird) abgebildet wird. -> P(e|q) 
Grundlage für dieses Modell ist das two-stage language Model -> Kombiniert relevance und cooccurrence model 

 
* 	P(d|q) = (document relevance model), also die Wahrscheinlichkeit, dass Dokument d für die query q relevant ist. (wird mit Hilfe des standard language models geschätzt)
* 	P(q|d,q) = co-coccurence model, also das Ausmaß, in welchem eine Person mit einem Dokument anhand einer query verbunden wird
 
* 	Zur Berechnung dieses Models werden keinerlei Informationen der Query selbst benutzt, daher sind Kandidat e und query q bedingt unabhängig. 
 
* 	P(e) ist die Wahrscheinlichkeit eines Kandidaten und P(q) die Wahrscheinlichkeit einer Query. 
Da P(q) eine Konstante (für die gegebene Query) ist, kann es weggestrichen werden
-> Somit wird die Wahrscheinlichkeit, dass Kandidat e ein Experte für die geben Query q ist proportional zur Wahrscheinlichkeit dass die Query den Kandidaten liefert (gewichtet von dem Glauben, dass Kandidat e  ein Experte ist)
 
-> topic generation models
 

##### Topic Generation Models:
 
Ranked Kandidaten anhand P(e|q), also der Wahrscheinlichkeit, dass ein candidate e ein Experte des gegebenen Query Topics q ist.
Modell basieren auf generative language modeling Techniken
 
* Beim Language Modelling geht es darum ein language model für jedes Dokument zu ermitteln und dann das Dokument nach der Wahrscheinlichkeit, dass die Query mit dem Modell übereinstimmt, zu ranken. D.h. wie hoch ist die Wahrscheinlichkeit, dass wir beobachten können, dass diese query dieses Dokument ausgibt.
 
Standard language modeling berechnet die query-Wahrscheinlichkeit P(q|d) als Produkt der individuellen Term Wahrscheinlichkeiten:
 
 
* N(t,q) steht für die Anzahl wie oft Term t in query q vorkommt
* P(t|d) ist das document language model.
-> also die Wahrscheinlichkeit, dass Term t im gegeben Dokument d vorkommt
 
Problem: Wenn ein Query-Term nicht in einem Dokument vorkommt, bekommt das Dokument eine Wahrscheinlichkeit von 0.
-> Deshalb muss gewährleistet werden, dass alle Term-Wahrscheinlichkeiten größer als 0 sind
-> in diesem Fall wird aus P(t|d) P(t|θd)
 
 
Fokus liegt auf P(q|e), also der Wahrscheinlichkeit, dass query topic q mithilfe eines probabilistischen Models (basierend auf dem Kandidaten) angefertigt wurde. 
-> zwei Modelle 
1. Candidate model: textliche Repräsentation des Wissens wird anhand der Dokumente, mit welchen die Person verbunden wird, gebaut. Danach wird die Wahrscheinlichkeit, der query topics angesicht des candidate models ausgerechnet. 
 
* Modelliert den Kandidaten nicht direkt
* Stattdessen werden Dokumente modelliert und abgefragt. Anschließend wird der Kandidat. Welcher mit dem Dokument verbunden wird als möglicher Experte angenommen
* P(q|d,e) = Kennzahl, wie sehr Dokument d die Annahme vertritt, dass experte e tatsächlich ein Experte für query q ist.
 
-> wir können sagen, dass Worte und Kandidaten angesichts des Dokuments unabhängig sind. Deshalb ist P(t|d,e) = P(t|θd):
 
* P(d|e) = Gewichtsfunktion, welche darstellt, wie gut das Dokument den Kandidaten beschreibt. 
 
 
 
##### Docoment model: ruft das Dokument ab, was das Topic des Fachwissens am besten beschreibt und bestimmt dann die Kandidaten, welche mit diesem Dokument verbunden sind als mögliche Experten.
•	Versucht zu errechnen, wie wahrscheinlich es ist das ein Kandidat eine query q produziert hat (anhand des Produkts aller Terme innerhalb der Query)
•	 
•	Man muss ein sogenanntes smoothing durchführen, da man nicht mit einer Wahrscheinlichkeit von 0 weiterrechnen kann:
 
•	P(t|e) ist die Wahrscheinlichkeit eines Terms bei einem Kandidaten. P(t) ist die Wahrscheinlichkeit eines Terms innerhalb des Dokumentes-Repositorys und λ (Lambda) ist der smoothing Parameter. 
•	Um (Pt|e) berechnen zu können, werden Dokumente wie eine Brücke zwischen Term t und Kandidaten e benutzt:
 
 
 
•	Das heißt, dass die Wahrscheinlichkeit einen Term auszuwählen der einem Kandidaten gegeben wurde, auf der Stärke des gleichzeitigen Auftretens von Term und Kandidaten in einem Dokument (P(t|d,e)), gewichtet nach der Stärke der Verbindung zwischen Dokument und Kandidat (P(d|e)).  basiert.
 
•	Wir können also sagen, dass term t von einem Kandidaten e generiert wurde, in dem er ein  Dokuments d  von der Dokumentensammlung mit der Wahrscheinlichkeit P(d|e)  generierte und dann wurde der Term t von dem Dokument d mit der Wahrscheinlichkeit P(t|d,e) generiert. 
 
 
•	Wenn man dies alles zusammenfügt erhalten wir die Finale Formel für die Einschätzung, einer Query angesichts des Kandidaten Models:
 
 
 
-> Beide Modelle ignorieren mögliche Beziehungen zwischen Worten und Kandidaten, welche in einem Dokument vorkommen 
 
-> es gibt extra entwickelte Dokument Repräsentation, die die Distanz zwischen Query Termen und Kandidaten errechnen und das Gewicht der Abhängigkeit der Query und der Kandidaten zu bestimmen.
 
Angesichts eines einzelnen Terms t sieht die Formel wie folgt aus: 
 
 
•	N = Länge des Dokuments. 
•	δd(i, t) = Indikatorfunktion. 1 =  wenn Term an der Position i im Dokument t ist, sonst 0.
•	Z = Normalisierung Konstante, die dafür sorgt, dass eine Verteilung gewährleistet ist. 
•	K(t,e) = non-uniform Funktion. Kann zur Konstanten Funktion 1/N konvertiert werden
-> weist jedem Term, der dem bag-of-word entspricht, die gleiche Wahrscheinlichkeit zu 
 
 
 
•	(Nur einzelne fixed-size windows werden verwendet, ranging from 20 to 250)
 
 
•	Es gibt auch mixe, in welchen Modelle sowohl aus Kandidaten Models als auch aus global language models bestehen
 
 
•	 
 
o	Das Schätzen von non-relevance models ist problematisch:
	Das Problem ist, dass man nicht beweisen kann, dass Kandidaten keine Experten sind
 
 
 
 
 
o	Discriminative Probabilistic Models
	 hält die Verbindung zwischen Kandidaten und Topic fest, in dem es die binärbedingte Wahrscheinlichkeit ausrechnet, ob ein Kandidat-Topic-Paar relevant ist
	Neigen dazu niedrigere asymptotische Fehler zu haben, wenn sich die Trainings-Set-Größe erhöht
	Wenn Trainings Daten verfügbar sind werden sie präferiert 
	Weniger Modellannahmen, lassen Daten für sich selbst sprechen
	Beispiel: Learning to Rank Models
	DLF discriminative learning framework) Basieren auf einer Originalen IR Theorie: PRP (probability ranking principle)
•	Dokumente sollten nach ihrer abnehmenden Relevanzwahrscheinlichkeit sortiert werden
•	Binäre Relevanzeinschätzung: 1 = relevant, 0 = 0 nicht relevant
 
 
•	Angesichts des Kandidaten e und der query q wird die Chancenverteilung für das Ranking des Kandidaten verwendet
•	DLF Sieht Expertenranking als typische binäres Klassifikationsproblem an und behandelt query-Experten-Paare, wenn sie relevant sind als positive Daten und wenn sie irrelevant sind als negative Daten
 
•	Wenn man zu jedem experten-query paar (ek,qm) (von welchen angenommen wird, dass diese unabhängig generiert werden) die Relevanzeinschätzung rmk angibt, ergibt sich folgende Formel für die bedingte Wahrscheinlichkeit: 
 
 
•	Rmk = Relevanzeinschätzung
•	L = bedingte Wahrscheinlichkeit
•	ek,qm =  experten-query paar
•	M = Anzahl der Querys
•	K = Anzahl der Experten
•	P wird zu Pθ parametrisiert
 
 
•	Es lassen sich zwei probabilistisch Modelle vom DLF ableiten:
•	Arithmetic Mean Discriminative (AMD)
•	Dokument d bildet hier auch eine Brücke zwischen Experten e und query q
•	Entweder muss d relevant für q sein, oder e ist relevant für d
•	Die endgültige Relevanzeinschätzung wird getroffen, in dem man über alle Dokumente geht:
 
 
 
•	P(r1 = 1|q,dt) = query-document Relevanz
•	P(r2 = 1|e,dt) = document-Kandidaten Verbindung
•	P(dt) = vorherige Wahrscheinlichkeit eines Dokuments
-> Mit höheren Werten in diesen beiden Variablen würde ein Dokument mehr am Wert Pθ(r = 1|e,q) beitragen
-> sind beide mithilfe einer logistischen Funktion über eine lineare Kombination der Features modelliert und werden normalerweise wie folgt parametrisiert:
 
 
 
 
•	σ(x) = 1/(1 + exp(−x)) ist die Standard logistische Funktion
•	fi(q,dt) = Query-Dokument Feature, welches die Relevanz eines Dokumentes mit Bezug auf die Abfrage identifiziert
•	gj(e,dt) ist ein Dokument-Kandidaten Feature, welches die Stärke der Dokument-Kandidaten Verbindung beschreibt
•	αi and βj sind Gewichtungsparameter, welche durch das Erhöhen der bedingten Wahrscheinlichkeit innerhalb der Testdaten gelernt wurden
 
•	Pθ(r = 1|e,q) ist das arithmetische Mittel von P(r = 1|q, d,e) mit Bezug auf das Dokument d
•	Da sich im Machine Learning gezeigt hat, dass sich das geometrische Mittel öfter besser eignet, wurde ein alternatives Model, das geometric mean discriminative (GMD) Model entworfen, bei welchem Pθ(r = 1|e,q) mit Hilfe des geometrischen Mittels modelliert wird
 
•	Daten werden mit Hilfe von Trainingsdaten automatisch gelernt anstatt manuelle implementiert und angepasst zu werden. 
•	Relevanz eines Experten wird explizit in Bezug auf eine Abfrage gemessen
 
 
 
•	Learning to Rank:
•	Automatische Konstruktion eines Rankingmodells mit Hilfe von Trainingsdaten
•	Punktweise, paarweise oder Listweise
•	DLF kann auch als punktweise L2R angesehen werden
 
AMD und GMD übertreffen viele andere Modelle (wie das Candidate Model)
 
-> Fehlerhafte, falsch ausgewählte oder nicht vorhandene Trainingsdaten können diesen Effekt sehr schnell zerstören! In solchen Fällen sind generative Modelle vorteilhafter
 




### Kapitel 5.4 - 5.7