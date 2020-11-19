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
* 	Wie finden wir angesichts einer Aufgabe oder mehrerer Aufgaben ein Expertenteam, das die Aufgabe(n) erfüllt? Z.b.: inhaltsbezogene Rankings von Experten und Themen mit Einschränkungen wie Vielfalt, Arbeitsbelastung usw.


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

![](https://i.ibb.co/vLyRS81/Bild1.png)

 
* 	P(d|q) = (document relevance model), also die Wahrscheinlichkeit, dass Dokument d für die query q relevant ist. (wird mit Hilfe des standard language models geschätzt)
* 	P(q|d,q) = co-coccurence model, also das Ausmaß, in welchem eine Person mit einem Dokument anhand einer query verbunden wird
 
* 	Zur Berechnung dieses Models werden keinerlei Informationen der Query selbst benutzt, daher sind Kandidat e und query q bedingt unabhängig. 

![](https://i.ibb.co/mzWvD2g/BIld2.png)
 
* 	P(e) ist die Wahrscheinlichkeit eines Kandidaten und P(q) die Wahrscheinlichkeit einer Query. 
Da P(q) eine Konstante (für die gegebene Query) ist, kann es weggestrichen werden
-> Somit wird die Wahrscheinlichkeit, dass Kandidat e ein Experte für die geben Query q ist proportional zur Wahrscheinlichkeit dass die Query den Kandidaten liefert (gewichtet von dem Glauben, dass Kandidat e  ein Experte ist)
 
-> topic generation models
 

##### Topic Generation Models:
 
Ranked Kandidaten anhand P(e|q), also der Wahrscheinlichkeit, dass ein candidate e ein Experte des gegebenen Query Topics q ist.
Modell basieren auf generative language modeling Techniken
 
* Beim Language Modelling geht es darum ein language model für jedes Dokument zu ermitteln und dann das Dokument nach der Wahrscheinlichkeit, dass die Query mit dem Modell übereinstimmt, zu ranken. D.h. wie hoch ist die Wahrscheinlichkeit, dass wir beobachten können, dass diese query dieses Dokument ausgibt.
 
Standard language modeling berechnet die query-Wahrscheinlichkeit P(q|d) als Produkt der individuellen Term Wahrscheinlichkeiten:

![](https://i.ibb.co/NF6c5Hq/Bild3.png)
 
 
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

![](https://i.ibb.co/5ThzTRY/Bild4.png)

* P(q|d,e) = Kennzahl, wie sehr Dokument d die Annahme vertritt, dass experte e tatsächlich ein Experte für query q ist.
* Wenn man annimmt, dass die Terme unabhängig sind sieht dies wie folgt aus:

![](https://i.ibb.co/qDXs5F1/bild5.png)

-> wir können sagen, dass Worte und Kandidaten angesichts des Dokuments unabhängig sind. Deshalb ist P(t|d,e) = P(t|θd):
 
![](https://i.ibb.co/b64HQpp/bild6.png)

* P(d|e) = Gewichtsfunktion, welche darstellt, wie gut das Dokument den Kandidaten beschreibt. 
 
 
 
##### Docoment model: 

* Ruft das Dokument ab, was das Topic des Fachwissens am besten beschreibt und bestimmt dann die Kandidaten, welche mit diesem Dokument verbunden sind als mögliche Experten.
* Versucht zu errechnen, wie wahrscheinlich es ist das ein Kandidat eine query q produziert hat (anhand des Produkts aller Terme innerhalb der Query)

![](https://i.ibb.co/bzc6Fcg/bild7.png)

* Man muss ein sogenanntes smoothing durchführen, da man nicht mit einer Wahrscheinlichkeit von 0 weiterrechnen kann:
 
![](https://i.ibb.co/HHJ4spj/bild8.png)

* P(t|e) ist die Wahrscheinlichkeit eines Terms bei einem Kandidaten. P(t) ist die Wahrscheinlichkeit eines Terms innerhalb des Dokumentes-Repositorys und λ (Lambda) ist der smoothing Parameter. 
* Um (Pt|e) berechnen zu können, werden Dokumente wie eine Brücke zwischen Term t und Kandidaten e benutzt:

![](https://i.ibb.co/gvf8Z3C/bild9.png)
 
* Das heißt, dass die Wahrscheinlichkeit einen Term auszuwählen der einem Kandidaten gegeben wurde, auf der Stärke des gleichzeitigen Auftretens von Term und Kandidaten in einem Dokument (P(t|d,e)), gewichtet nach der Stärke der Verbindung zwischen Dokument und Kandidat (P(d|e)).  basiert.
* Wir können also sagen, dass term t von einem Kandidaten e generiert wurde, in dem er ein  Dokuments d  von der Dokumentensammlung mit der Wahrscheinlichkeit P(d|e)  generierte und dann wurde der Term t von dem Dokument d mit der Wahrscheinlichkeit P(t|d,e) generiert. 

* Wenn man dies alles zusammenfügt erhalten wir die Finale Formel für die Einschätzung, einer Query angesichts des Kandidaten Models:

![](https://i.ibb.co/hXtKq4M/bild10.png)
 
-> Beide Modelle ignorieren mögliche Beziehungen zwischen Worten und Kandidaten, welche in einem Dokument vorkommen 
 
-> es gibt extra entwickelte Dokument Repräsentation, die die Distanz zwischen Query Termen und Kandidaten errechnen und das Gewicht der Abhängigkeit der Query und der Kandidaten zu bestimmen.
 
![](https://i.ibb.co/zmCYk1d/bild11.png)

* 	N = Länge des Dokuments. 
* 	δd(i, t) = Indikatorfunktion. 1 =  wenn Term an der Position i im Dokument t ist, sonst 0.
* 	Z = Normalisierung Konstante, die dafür sorgt, dass eine Verteilung gewährleistet ist. 
* 	K(t,e) = non-uniform Funktion. Kann zur Konstanten Funktion 1/N konvertiert werden
-> weist jedem Term, der dem bag-of-word entspricht, die gleiche Wahrscheinlichkeit zu 
 
* 	(Nur einzelne fixed-size windows werden verwendet, ranging from 20 to 250)
* 	Es gibt auch mixe, in welchen Modelle sowohl aus Kandidaten Models als auch aus global language models bestehen

	
Das Schätzen von non-relevance models ist problematisch:
Das Problem ist, dass man nicht beweisen kann, dass Kandidaten keine Experten sind
 
 
#### Discriminative Probabilistic Models
Hält die Verbindung zwischen Kandidaten und Topic fest, in dem es die binärbedingte Wahrscheinlichkeit ausrechnet, ob ein Kandidat-Topic-Paar relevant ist.
Neigen dazu niedrigere asymptotische Fehler zu haben, wenn sich die Trainings-Set-Größe erhöht.
Wenn Trainings Daten verfügbar sind werden sie präferiert.
Weniger Modellannahmen, lassen Daten für sich selbst sprechen. Beispiel: Learning to Rank Models
(DLF discriminative learning framework) Basieren auf einer Originalen IR Theorie: PRP (probability ranking principle)
-> Dokumente sollten nach ihrer abnehmenden Relevanzwahrscheinlichkeit sortiert werden
-> Binäre Relevanzeinschätzung: 1 = relevant, 0 = 0 nicht relevant

![](https://i.ibb.co/W0WSp4g/bild12.png)
 
Wenn man zu jedem experten-query paar (ek,qm) (von welchen angenommen wird, dass diese unabhängig generiert werden) die Relevanzeinschätzung rmk angibt, ergibt sich folgende Formel für die bedingte Wahrscheinlichkeit: 

![](https://i.ibb.co/k6HR7Rz/bild13.png) 
 
* 	Rmk = Relevanzeinschätzung
* 	L = bedingte Wahrscheinlichkeit
* 	ek,qm =  experten-query paar
* 	M = Anzahl der Querys
* 	K = Anzahl der Experten
* 	P wird zu Pθ parametrisiert
 
 
Es lassen sich zwei probabilistisch Modelle vom DLF ableiten:
##### Arithmetic Mean Discriminative (AMD):
* Dokument d bildet hier auch eine Brücke zwischen Experten e und query q
* Entweder muss d relevant für q sein, oder e ist relevant für d
* Die endgültige Relevanzeinschätzung wird getroffen, in dem man über alle Dokumente geht:
 
![](https://i.ibb.co/dDBRJKK/bild14.png) 
 
* P(r1 = 1|q,dt) = query-document Relevanz
* 	P(r2 = 1|e,dt) = document-Kandidaten Verbindung
* 	P(dt) = vorherige Wahrscheinlichkeit eines Dokuments
-> Mit höheren Werten in diesen beiden Variablen würde ein Dokument mehr am Wert Pθ(r = 1|e,q) beitragen
-> sind beide mithilfe einer logistischen Funktion über eine lineare Kombination der Features modelliert und werden normalerweise wie folgt parametrisiert:
 
![](https://i.ibb.co/pRfhxtK/bild15.png) 
![](https://i.ibb.co/1RqkgVS/bild16.png)
 
 
* 	σ(x) = 1/(1 + exp(−x)) ist die Standard logistische Funktion
* 	fi(q,dt) = Query-Dokument Feature, welches die Relevanz eines Dokumentes mit Bezug auf die Abfrage identifiziert
* 	gj(e,dt) ist ein Dokument-Kandidaten Feature, welches die Stärke der Dokument-Kandidaten Verbindung beschreibt
* 	αi and βj sind Gewichtungsparameter, welche durch das Erhöhen der bedingten Wahrscheinlichkeit innerhalb der Testdaten gelernt wurden
 
* 	Pθ(r = 1|e,q) ist das arithmetische Mittel von P(r = 1|q, d,e) mit Bezug auf das Dokument d

Da sich im Machine Learning gezeigt hat, dass sich das geometrische Mittel öfter besser eignet, wurde ein alternatives Model, das geometric mean discriminative (GMD) Model entworfen, bei welchem Pθ(r = 1|e,q) mit Hilfe des geometrischen Mittels modelliert wird
 
Daten werden mit Hilfe von Trainingsdaten automatisch gelernt anstatt manuelle implementiert und angepasst zu werden. 
Relevanz eines Experten wird explizit in Bezug auf eine Abfrage gemessen
 
 
AMD und GMD übertreffen viele andere Modelle (wie das Candidate Model) 
-> Fehlerhafte, falsch ausgewählte oder nicht vorhandene Trainingsdaten können diesen Effekt sehr schnell zerstören! In solchen Fällen sind generative Modelle vorteilhafter
 



### Kapitel 5.4 - 5.7

#### 5.4 Voting Models
* 	inspiriert durch Bereich Data Fusion (auch bekannt als metasearch techniques)
* 	Data Fusion techniques: Kombinieren von Daten aus verschiedenen Quellen, um eine höhere Konsistenz zu erzielen + bessere Performance
* 	Kontext Expert Finding (Annahme): 
* 	Die gerankte Ergebnisliste der Dokumente für eine Query ist ein Voting für Candidate Experts, die erwähnt werden (metadata, zitiert)
* 	Aggregieren der Scores vom gleichen System für die Candidates der einzelnen Dokumente
* 	Simplest Method: Binary Votes (Macdonald und Ounis)
* 	Die Kandidaten werden nach der Anzahl erhaltener Dokumente, in denen die Kandidaten Erwähnung finden gerankt.
* 	base line für Voting Model
* 	Reciprocal Rank (RR) data fusion technique (=wechselseitig) (Rank based technique)
* 	Der Rang eines Candidate Experts wird bestimmt durch die Summe der Reciprocal Ranks der Dokumente, in denen der Candidate erwähnt wird.
	 
* 	Bsp.: Ergebnisliste mit 10 Dokumenten
* 	Frau Müller: 1/4 + 1/2 = 0,75
* 	Herr Winter: 1/4 + 1/6 = 0,4167   
* 	Herr Maier: 1/3 + 1/6 + 1/9 = 0,6111 
* 	Com-SUM
* 	nutzt die eigentlichen Relevance Scores von gerankten Documents
* 	CombMNZ
* 	Verwendete die eigentlichen Relevance Scores von gerankten Dokumenten
* 	Summe der Relevance Scores der Dokumente, in denen der Candidate erwähnt wird
	 
* 	s(d,q) = Document Relevance Score 
* 	|{d : e ∈ d,d ∈ R(q)}| = Anzahl der Dokumente mit Erwähnung
* 	Es gibt noch weitere Data fusion Verfahren, die mit Minimum, Maximum, Median, Average von Relevance Scores arbeiten
* 	Problem: 
	Candidates, die in vielen weniger relevanten Dokumenten erwähnt werden, werden höher gerankt als Candidates, die in wenigen sehr relevanten Dokumenten erwähnt werden
* 	Lösungsvorschläge --> Normalisierung
* 	Normalisierung der candidate Scores: (Normalization 1)
	 
* 	|{d : e ∈ d}| = Anzahl der Dokumente, in denen e erwähnt wird
* 	Normalization 2:
	 
* 	avgl = average document length der ganzen Collection
* 	α > 0 = Anzahl der candidate profiles(?)
 
 
#### 5.4.1 Evaluation
* 	nicht alle Methoden sind gleich effektiv
* 	Unter den besten Methoden: CombSUM und CombMNZ
* 	die exponentiellen Varianten expCombSUM und expCombMNZ sind noch effektiver, weil Exponentialfunktion erhöht die Scores der Top ranked documents mehr im Vergleich zu den Bottom ranked documents --> und dadurch aussagekräftiger
* 	RR zeigt gute Perfomance bei P@10
* 	Highly ranked documents eines Experten haben mehr Aussagekraft
* 	CombMAX
* 	zeigt Wichtigkeit von top ranked documents
* 	CombANZ, CombMIN, expComANZ keine gute Performance
* 	zu sehr auf lowly scored documents fokussiert
* 	Macdonald und Ounis haben Normalization 1 und 2 evaluiert
* 	Ergebnis: Normalization2 ist effektiver
 
 
 
 
 
#### 5.5 Graph-based Models
* 	Die zuvor beschriebenen Modelle basieren alle auf der Analyse der Dokumente auf Textbasis, in denen candidate experts direkt erwähnt wird (directly related)
* 	metadata oder cited im Dok selbst
	--> Relationen zwischen Personen und Dokumenten, implizit und explizit
 
* 	Diese Relationen werden in expertise graphs dargestellt
* 	expertise graphs

![](https://i.ibb.co/N7rrsDp/bild17.png)
	 
* 	Vertices/Nodes: Dokumente (schwarz) und candidate experts (weiß)
* 	Edges: Relationen
* 	Personen mit ähnlichem Fachbereich/Expertise sind nah beieinander
* 	es gibt nicht nur Relationen zwischen Dokument-Person, sondern oft auch zwischen Dokumenten oder organisatorische Verbindungen zwischen candidate experts
* 	Es können weitere Entitäten/Connections via Nodes hinzugefügt werden
* 	z.B. Locations oder Events, Unternehmen/Abteilungen
* 	LinkedIn
* 	Größe und Dichte des expertise graph kann abhängig sein von der Query und der Anzahl erhaltener Dokumente
* 	im einfachsten Fall ist der graph query-independent und umfasst die ganze Collection (oder die ganze Organisation)
 
##### 5.5.1 Query-dependent Graph-based Expert Finding
* 	Prozess:
* 	User stellt eine Query
* 	User wählt ein Dok aus der gerankten Response aus
* 	User macht eine Liste von candidate experts, die im Dok erwähnt wird
* 	User wählt einen der candidates als Expert für die query topic aus.
* 	Die Wahrscheinlichkeit ein Dokument auszuwählen hängt vom relevance score (P(d|q) ab
* 	User suchen immer nur in den top ranked documents
* 	Auswahl der experts ist abhängig von P(e|d,q) --> Die Wahrscheinlichkeit, dass ein candidate expert e einem Teil des Dokuments d zugeordnet wird, welches relevant für query q ist
* 	Prozess kann als one-step relevance probability propagation process von Doks zu related candidate experts bezeichnet werden
 
* 	Die Suche nach Expertise kann aus wiederholenden User Actions bestehen, abhängig von den Informationen in einem expertise graph
* 	Beispiel: In einem expertise graph mit person-document, document-document und person-person Edges
* 	(1) Jederzeit: (a) ein zufällig ausgewähltest Dokument lesen oder (b) einen Candidate Expert zufällig auswählen
* 	(2) Nach dem Lesen eines Dokuments: (a) Eine in dem Dokument erwähnte Person kontaktieren oder (b) nach weiteren verlinkte Dokumente suchen und eines davon lesen
* 	(3) Nach dem Kontaktieren eines Candidate Experts: (a) weitere Dokumente, in denen der Candidate erwähnt wird, lesen oder (b) einen anderen Candidate Experten, der in Verbindung mit dieser Person steht, kontaktieren (z.B. nach Empfehlung)
 
* 	Multi-step relevance probability dissemination (Verbreitung) in topic-spezifischen expertise graphs, bestehend aus Personen und Top retrieved Dokumenten
* 	von Sedyukov et al
* 	Hintergrund: Den "random walk" auf die most relevant documents begrenzen
 
* 	Es gibt drei Expert Finding methods:
1.  	finite
2. 	infinite 
3. 	specialized parameter-free random walk
* 	Infinite random walk model
* 	Expertensuche als non-stop process realistisch wenn ein User ein konstantes information need hat
* 	User schaut sich immer wieder Nodes von Dokumenten oder Candidates an --> infinite number of steps
* 	jump transitions damit der User in der Nähe der relevanten Doks bleibt, gibt es jump transitions
* 	PJ (d) = P(d|q) --> Wahrscheinlichkeit eines jump transitions ist gleich mit der Wahrscheinlich, dass das Dokument relevant ist für die query
	--> dadurch werden candidate experts, die näher an relevanten Doks sind, häufiger angeschaut
 
* 	absording walk model
* 	Wahrscheinlichkeit, den candidate expert mit minimaler Anzahl an Schritten zu finden, indem den walk von einem der relevanten Doks beginnt
* 	"The candidate node being evaluated is only self-transient and hence becomes the final destination of the walk." (self-transient = selbst vergänglich)
 
 
##### 5.5.2 Query-independent Graph-based Expert Finding
* 	Expertensuche durch Messen der Centrality in organisatorischen oder öffentlichen Social Networks
* 	Relevanz vom Inhalt der Dokumente wird hierbei oft ignoriert
* 	Dokumente werden hier nur als "Kontext" verwendet, um Relationen zwischen Candidates zu finden, die gemeinsam in einem Dokument Vorkommen (co-occurence)
* 	Annahme: Candidates, die besonders zentral in der Community angesiedelt sind, können wichtige Fragestellung in diesem Bereich beantworten
*	--> funktioniert für spezialisierte Communitys oft ganz gut
	--> In Networks mit verschiedenen Fachbereichen sind die zentralen Personen aber auch keinen Allwissenden

## Kapitel 7

#### Schreibweise des Namens:
* mehrere Vornamen (Wie wird die Person wo genannt)
* 	weit verbreitete Namen (Handelt es sich hier um die Person, die auch wirklich der Experte ist?)
* 	Name taucht in einem Dokument auf ≠ Experte (es kann z.B. eine Danksagung sein o.ä.)
* 	Tätigkeit bzw. berufliche Bezeichnung kann nicht immer als Expertenbezeichnung gewertet werden (Projektmanager, Manager, Entwickler etc. sind nicht immer eindeutig)
* 	Suchanfragen sind ein weiteres Problem: Welchen Ansatz geht man nach?
* 	Stemming: Wie tief sollte man gehen?
* 	as-you-type: Gibt man dem Suchenden Vorschläge an? (z.B. „Information…“ folgt dann „..Retrieval“ oder „..Science“ etc.)
* 	Bilder der Experten: gibt man diese mit?
* 	JA: Wiedererkennungswert d. Person/Experten
* 	Nein: Kann den Suchenden verunsichern (z.B. Junge Person kann ≠ Experte wahrgenommen werden)

#### Lösungsansätz im Paper:
* 	„Dokumentenranking ist eine Schlüsselkomponente von Experten-Suchsystemen“
„Der Dokumentenkorpus wird zur Anfrage durchsucht und es wird ein Ranking erstellt. Im Anschluss wird die Häufigkeit der Namen gezählt und daraus lassen sich die Experten ableiten. (Je häufiger ein Name mit dem Topic zusammen vorkommt desto „mehr“ wird diese Person zum Experten.)
* 	„Gutes Dokumenten Retrieval ist nicht unbedingt gleich gutes Experten Retrieval“ (aus den vorher genannten Gründen)
* 	„Auch nicht relevante Dokumente können gute Nachweise für Expertenwissen liefern.“ („..the documents may not exactly be on-topic..“) z.B. Topic „Information Retrieval“ wird gesucht, Experte veröffentlich aber unter dem Topic „Stemming“ oder „Search Engine“
* 	„Um die Methode der Expertensuche zu verbessern ist wahrscheinlich die Optimierung der Mean Average Precision der beste Weg“
* 	„Eine weitere Verbesserung wäre es ein Subset von Dokumenten zu nutzen. Diese werden durch die relevantesten Dokumente zu einer Anfrage definiert.“
