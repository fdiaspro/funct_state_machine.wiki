# C++ - Macchina a Stati Finiti con il Functor Pattern

Franco Diaspro
Ingegnere Elettronico Senior presso Aesys




INDICE
Introduzione	4
Descrizione macchina a stati da implementare	5
Introduzione al functor pattern	7
Implementare la macchina a stati con la policy del functor	9
Implementazione Macchina a Stati	11
Esecuzione della Macchina a Stati	14
Implementazione macchina a stati con due generatori di eventi.	16
Conclusioni	20
Riferimenti	20



# Introduzione
L’implementazione delle macchine a stati è eseguita con diversi approcci .Studiando il Functor pattern, ho avuto l’intuizione che questo pattern è perfetto per implementare una macchina a stati. Con questo obiettivo e per rendere un servizio alla didattica sia di chi usa i functor che di chi sviluppa macchine a stati finiti ho cominciato a sviluppare il progetto che descriverò in quest’articolo.
Il codice del progetto si può trovare in

https://github.com/fdiaspro/funct_state_machine/releases/tag/vers_unique_ptr

Mentre il caso con i thread possiamo trovarlo al seguente link

https://github.com/fdiaspro/funct_state_machine/releases/tag/Thread_Vers





# Descrizione macchina a stati da implementare
La macchina a stati finiti è una modalità per descrivere un processo che si basa su due entità
Lo stato
L’evento che implica la transizione di stato
Nella figura seguente ne possiamo vedere un esempio: abbiamo modellato un motore elettrico che tramite un potenziometro può 
Partire
Variare la velocità
Fermarsi
Spegnersi

La modellizzazione del processo è molto semplice: si parte da uno stato IDLE nel quale si permane a meno che non venga dato un comando con velocità superiore a zero ed in questo caso il motore va in START.  In START se si varia la velocità si va in CHANGE SPEED se la velocità e maggiore di zero, altrimenti in STOP.  In CHANGE SPEED si rimane fintanto che non si dà velocità pari a zero, in questo caso si va in STOP. Da STOP o si dà velocità maggiore zero e si torna in CHANGE SPEED, oppure con zero si torna in IDLE (spegnendo il motore).
Questo semplice processo lo implementeremo utilizzando come linguaggio il C++11.


# Introduzione al functor pattern
Andiamo a descrivere in questo paragrafo una versione semplificata del functor pattern. Questa metodologia di programmazione utilizza i template: grazie a questa tecnica possiamo indicare un approccio (policy) per affrontare problematiche che saranno poi implementate attraverso le classi che svilupperemo: le classi che implementano la policy sono dette “policy classes”. Attraverso l’utilizzo di diverse tipi di classi nella specifica dei template possiamo utilizzare questo modello in un’infinità di casi.

La policy che stiamo ora osservando ci dice che abbiamo una classe P che utilizziamo come Parametro dell’operator() (Functor) che poi ci restituirà una classe di tipo R come Risultato.
Quindi ricapitolando abbiamo tre attori
Una classe che rappresenta i parametri in ingresso 
Una classe che implementa la policy
Una classe che è il risultato di una elaborazione
Con queste elementi in mente possiamo affrontare il successivo paragrafo.

  


# Implementare la macchina a stati con la policy del functor

Nel precedente paragrafo abbiamo visto un modello (policy) che ha un classe, utilizzata come parametro, una classe che attraverso un suo operatore riceve questo parametro lo trasforma in un risultato. Ora pensiamo a cosa è una macchina: uno stato riceve un evento ed attraverso una regola va in un’altro stato (che potrebbe essere il medesimo). Quindi se riprendiamo i tre punti visti nel paragrafo precedente possiamo riepilogare nel modo seguente
P → Event Data
R → State
operator() → Transition Link

Quindi la classe P assume il ruolo di evento, la classe R assume il ruolo di stato mentre il functor rappresenta l'operatore che governa la transizione di stato e che restituirà il nuovo stato. 

Sopra l’implementazione della classe EventData, mentre di seguito la classe che definisce la policy per la macchina a stati che semplicemente ricalca il functor visto nel paragrafo precedente.

Possiamo cominciare a pensare alla classe che rappresenta lo stato ed a quelle che contiene l’operatore che governa la transizione come la stessa classe: nel prossimo paragrafo vedremo come.

# Implementazione Macchina a Stati
Con gli elementi visti in precedenza possiamo passare ad implementare una soluzione software per il processo descritto nel paragrafo Descrizione macchina a stati da implementare. Per prima cosa andiamo a definire la classe EventData che nel nostro caso sarà la velocità

In questo caso la velocità si può rappresentare con un intero positivo, ma se si hanno altri tipi di evento, si possono  modellare con un’opportuna  classe  e poi utilizzarla nella specializzazione della classe EventData.
Adesso dobbiamo definire gli stati, per questo definiremo una classe che avrà memoria dello stato attuale, della velocità attuale ed avrà un operatore che sarà in grado di portarci nel nuovo stato nel caso di arrivo di un evento: per fare questo quando specializziamo la StateMachine. Come R (Stato) utilizzeremo un puntatore alla classe engineMachineState, in questo modo il compilatore accetterà la definizione di una classe per la specializzazione prima che essa sia completamente definita.
Il functor sarà virtuale puro perchè sarà definito nelle classi che implementano gli stati 

Ora avremo per ogni stato una classe che specifica lo stato e garantisce la coerenza delle successive transizioni. Andiamo a vedere il caso dello stato IDLE. In questo caso implementiamo, come descritto nel diagramma degli stati, l’accensione oppure il permanere in IDLE


Quindi il functor, che implementa la transizione dello stato, verifica il valore della velocità: se è zero restituisce un altro IDLE STATE, mentre se è maggiore di zero, porta il motore in START e fissa propriamente la velocità.
Analogamente sono stati sviluppati gli altri stati, il codice completo si può trovare in  https://github.com/fdiaspro/funct_state_machine/releases/tag/pointer_version.
 
 

















# Esecuzione della Macchina a Stati
Ora andiamo a vedere come usare la macchina a stati implementata, nella figura di seguito ne vediamo un esempio.

 Carichiamo una serie di eventData in un vettore, nel nostro caso è un vettore interno all’applicazione ma gli eventData potrebbero arrivare da una coda di rete. Un ciclo for scoderà gli elementi dal vettore e li fornirà alle classi della macchina a stati determinandone l’evoluzione come mostrato di seguito











# Implementazione macchina a stati con due generatori di eventi.
Ora andiamo a vedere come abbiamo implementato il modello descritto nel paragrafo precedente. Le due sorgenti le abbiamo  implementate con due thread che riempiono lo standard vector eventData attraverso la thread function. La thread function riceve per reference il vettore degli eventi e lo riempie con una cadenza che passiamo ugualmente dall’esterno. Per semplicità passiamo anche la velocità da impostare al thread, questo è uno sporco trucco per capire da quale thread arriva l’evento. La cadenza di generazione degli eventi ha valori temporali alti per un processo real time. Come già detto nel primo articolo, nel nostro caso riempiamo noi il vector ma in un caso reale questi eventi potrebbero arrivare dalla rete o prodotti sul campo da sensori o trasduttori. 

Il blocco che governa le transizioni di stato l’abbiamo tolto dal main e l’abbiamo messo in un thread separato che preoccupa guida l’evoluzione della macchina a stati. In questo modo lasciamo il main al suo mestiere: istanziare e coordinare risorse. La funzione moveEngine sarà quella che implementa l’evoluzione della macchina a stati;  contiene un ciclo while all’infinito, questo è un caso tipico delle applicazioni real time: è buona norma mettere una funzione di sleep in ciclo così definito, altrimenti potrebbe finire che assorbe tutte le risorse dell’host mandando la macchina in crash (un modo semplice per implementare un virus: dare una priorità di livello kernel ad un processo con un while infinito).

A questo punto ci rimane di dare uno sguardo al main che come detto si limita ad istanziare i tre thread che implementano il processo ed attendere la fine dei due thread che generano gli eventi.

Una cosa che mi piace sottolineare è che in questo secondo articolo non abbiamo assolutamente parlato degli oggetti che implementano la macchina a stati  ma ci siamo limitati a descrivere le modalità con cui usare questi oggetti. Questo dimostra l’astrazione progettuale che permettono le tecniche di programmazione ad oggetti e dei modelli di progettazione (design pattern). Di seguito mostriamo una parte dell’esecuzione del programma 

Possiamo vedere come gli eventi vengano elaborati quasi in real time e vediamo come il programma termina quando le due thread-function dei generatori di eventi terminano.








# Conclusioni
In conclusione vogliamo ricordare l’obiettivo di questa attività: fornire una metodologia per l’implementazione di una macchina a stati. Abbiamo poi implementato questa metodologia in C++11 cercando di mostrare a livello basilare le proprietà dei nuovi oggetti. La disponibilità di oggetti sempre più complessi, uniti ad una strategia di programmazione appropriata riesce a semplificare lo sviluppo del codice migliorando il carico di attività all’interno dei gruppi di lavoro. Inoltre se il codice adotta dei modelli semplici si rende più immediata  la condivisione  e la manutenzione del codice stesso.

# Riferimenti
State Machine Design in C++, CodeProject, by David Lafreniere, 20 Feb 2019
C++ State Machine with Threads, CodeProject, by David Lafreniere 26 Jan 2019
Modern C++ Design: Generic Programming and Design Patterns Applied, By Andrei Alexandrescu, Addison Wesley, February 01, 2001
Learn Advanced C++ Programming, by John Purcell, Udemy, Corso Online
Effective Modern C++: 42 Specific Ways to Improve Your Use of C++11 and C++14, Scott Meyers, O’Reilly, dic 2014




