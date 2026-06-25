# Teoria dei Database

> **Confine delle fonti.** Le sezioni 1–10 e la discussione sulla BCNF sintetizzano le dieci serie di slide Baralis. Le definizioni dei servizi del DBMS, degli attributi derivati, dei vincoli di dominio/tupla e il trattamento completo di 1NF, 2NF e 3NF sono integrazioni accademiche standard, perché le slide non li sviluppano completamente. Queste integrazioni sono indicate con **Integrazione**.

## 1. Basi di dati e DBMS

### Quale problema risolve

Un sistema informativo ha bisogno di dati persistenti e condivisi che sopravvivano ai singoli programmi. Mantenere file separati per ogni applicazione crea duplicazione, versioni inconsistenti, controllo debole dell'integrità e accesso concorrente difficile.

### Cos'è

Una base di dati è una collezione organizzata e persistente di dati logicamente correlati, progettata per rappresentare le informazioni necessarie a un'organizzazione e alle sue applicazioni. Un DBMS (sistema di gestione di basi di dati) è il software che definisce, memorizza, interroga, aggiorna, protegge e amministra quella base di dati.

Un database relazionale è basato sul modello relazionale di Codd e sull'algebra relazionale. Rappresenta i dati come relazioni: matematicamente, insiemi di tuple su attributi. "Relazionale" viene dalla **relazione in senso matematico**, non semplicemente da collegamenti tra tabelle.

### Concetti chiave

- La base di dati è il nucleo informativo relativamente stabile di un sistema informativo più ampio; le applicazioni sono il software attraverso cui utenti e servizi operano su di essa.
- Il DBMS fornisce definizione e manipolazione dei dati, vincoli di integrità, controllo degli accessi, controllo della concorrenza, recupero delle transazioni e gestione fisica. **Integrazione:** questi servizi sono materiale accademico standard; le slide evidenziano soprattutto persistenza, centralità e separazione dalle applicazioni.
- L'indipendenza dei dati separa la rappresentazione concettuale/logica dalle scelte di memorizzazione fisica.
- Il ciclo di progettazione è: studio di fattibilità → raccolta e analisi dei requisiti → progettazione concettuale → progettazione logica → progettazione fisica → implementazione → validazione → produzione e manutenzione.
- La progettazione concettuale chiede **quali informazioni vanno rappresentate**. La progettazione logica e fisica decidono **come verranno rappresentate e memorizzate**.

### Esempio

Per la registrazione elettronica degli esami, la base di dati memorizza studenti, corsi, tentativi d'esame, date e voti. L'applicazione permette ai docenti di registrare gli esiti. Perdere un'applicazione è grave ma si può ricostruire; perdere la base di dati autorevole può significare perdere le informazioni dell'istituzione.

**Risposta orale:**

> "Una base di dati è una collezione organizzata e persistente di dati, progettata per rappresentare le informazioni necessarie a un'organizzazione. Il DBMS è il software che permette di definire, interrogare, aggiornare e proteggere questi dati, gestendo anche vincoli, concorrenza e transazioni. Nel modello relazionale, i dati sono organizzati in relazioni in senso matematico, cioè insiemi di tuple."

## 2. Modello Entità-Relazione (E/R)

### Quale problema risolve

Scrivere tabelle immediatamente incoraggia scelte implementative prima di aver compreso il dominio. Il modello E/R descrive il significato e i vincoli dei dati indipendentemente dal futuro DBMS e modello logico.

### Cos'è

Il modello E/R è un modello concettuale che rappresenta insiemi di oggetti reali come **entità**, associazioni logiche tra di essi come **relazioni/associazioni**, e proprietà elementari come **attributi**. Un'occorrenza di entità è un membro specifico di un insieme di entità; un'occorrenza di associazione è una combinazione specifica di occorrenze di entità partecipanti.

### Concetti chiave

- **Entità:** una classe rilevante di oggetti con significato autonomo, come `Studente` o `Corso`.
- **Associazione:** un legame logico tra entità, come `SuperaEsame(Studente, Corso)`. Non confondere un'associazione E/R con una relazione del modello relazionale (tabella).
- **Attributo semplice:** un valore elementare, come `cognome`.
- **Attributo composto:** un valore scomponibile in componenti significativi, come `indirizzo(via, numero, CAP, città)`.
- **Attributo multivalore:** può avere più valori per un'occorrenza, come le specializzazioni di un medico. La cardinalità massima è N.
- **Attributo derivato:** calcolabile da altri fatti memorizzati, come l'età dalla data di nascita o la media dei voti dagli esami superati. **Integrazione:** l'etichetta formale è standard; le slide discutono e documentano le regole di derivazione esplicitamente.
- Gli attributi possono appartenere a entità o associazioni. Un voto appartiene all'associazione `TentativoEsame`, non allo studente o al corso singolarmente.
- Cardinalità degli attributi: `(0,1)` significa facoltativo e monovalente; `(1,1)` obbligatorio e monovalente; `(0,N)` facoltativo e multivalore; `(1,N)` obbligatorio e multivalore.
- La cardinalità delle associazioni è una coppia `(minimo, massimo)` su ogni entità partecipante. Minimo 0 = partecipazione facoltativa/parziale; minimo 1 = partecipazione obbligatoria/totale. Massimo 1 o N distingue uno da molti.
- Tipi di associazioni binarie: **1:1**, **1:N**, e **N:N**. Le cardinalità minime vanno comunque indicate perché "1:N" da solo non dice nulla sull'obbligatorietà.
- Un'associazione ricorsiva collega occorrenze della stessa entità; i nomi dei ruoli distinguono i lati, come `supervisore` e `subordinato`.
- Un'associazione ternaria collega tre entità simultaneamente. La cardinalità su un'entità si valuta fissando un'occorrenza di quell'entità e considerando le combinazioni delle altre due.
- Ogni entità deve avere almeno un identificatore: una combinazione minimale di attributi ed eventualmente associazioni identificanti che distingue univocamente le sue occorrenze.

### Esempio

`TentativoEsame(Studente, Corso, Data)` è ternaria perché lo stesso studente può tentare lo stesso corso in date diverse. `voto` è un attributo di quell'associazione.

**Risposta orale:**

> "Il modello Entità–Relazione descrive i dati a livello concettuale, senza pensare ancora alle tabelle. Un'entità rappresenta una classe di oggetti, un'associazione rappresenta un legame logico e un attributo descrive una proprietà. Le cardinalità minima e massima indicano se la partecipazione è facoltativa o obbligatoria e se il collegamento può essere uno oppure molti."

## 3. Identificazione esterna

### Quale problema risolve

Alcune entità hanno solo un identificatore locale: è unico dentro un contesto padre, ma non in tutta la base di dati. Trattare quel valore locale come globalmente unico unirebbe occorrenze distinte.

### Cos'è

L'identificazione esterna si verifica quando l'identificatore di un'entità include l'identificatore di un'altra entità raggiunta attraverso un'associazione identificante. L'entità dipendente è spesso chiamata entità debole. Il suo identificatore è composto dal suo identificatore parziale interno (se presente) più l'identificatore completo dell'entità proprietaria.

### Concetti chiave

- L'associazione identificante deve avere cardinalità `(1,1)` dal lato dell'entità debole: il proprietario non può essere assente né ambiguo.
- L'identificazione può essere a cascata, come `Stanza → Scaffale → Ripiano`, ma deve essere aciclica; altrimenti non esiste un punto di partenza identificato indipendentemente.
- Un'associazione non riceve un identificatore E/R. Se un'associazione sembra avere bisogno di un'identità propria, probabilmente nasconde un'entità che va modellata esplicitamente.
- Identificazione esterna e un'associazione 1:N ordinaria non sono equivalenti: solo nella prima la chiave del proprietario entra nella chiave primaria dell'entità dipendente durante la traduzione relazionale.

### Esempio

In un'università, `matricola` può identificare uno studente. In un database nazionale, è unica solo localmente, quindi `Studente` è identificato da `(Università, matricola)`.

**Risposta orale:**

> "Si usa l'identificazione esterna quando gli attributi interni di un'entità non bastano a identificarla in modo univoco. Per esempio, una matricola può essere unica solo all'interno di un'università: quindi lo studente viene identificato da università più matricola. Dal lato dell'entità debole, l'associazione identificante deve essere obbligatoria e uno a uno."

## 4. Generalizzazione

### Quale problema risolve

Un dominio può contenere un concetto generale con sottoinsiemi specializzati che condividono proprietà comuni ma hanno anche attributi o associazioni specifiche. Ripetere le proprietà comuni perde la struttura semantica "is-a" e crea duplicazione.

### Cos'è

Una generalizzazione è una relazione di sottoinsieme E/R tra una superclasse (entità padre) e una o più sottoclassi (entità figlie). Ogni occorrenza della sottoclasse è anche un'occorrenza della superclasse e ne eredita identificatore, attributi e associazioni. Le proprietà generali appartengono al padre; quelle specifiche del sottotipo appartengono alla figlia corrispondente.

### Concetti chiave

- **Copertura totale:** ogni occorrenza del padre appartiene ad almeno una figlia.
- **Copertura parziale:** alcune occorrenze del padre possono non appartenere a nessuna figlia.
- **Esclusiva/disgiunta:** un'occorrenza del padre appartiene al massimo a una figlia.
- **Sovrapposta:** un'occorrenza del padre può appartenere a più figlie.
- Una gerarchia è appropriata solo per una vera affermazione di sottoinsieme: "ogni Medico è Personale." Un'associazione generica non è una generalizzazione.
- Usare una specializzazione quando la figlia ha attributi o associazioni specifiche significative. Non spostare una proprietà specifica della figlia nel padre come campo nullable durante la progettazione concettuale.

### Esempio

`Atleta` specializzato in `Sciatore` e `Velista` può essere parziale e sovrapposto: alcuni atleti non praticano nessuno dei due sport elencati, e un atleta può praticare entrambi.

**Risposta orale:**

> "La generalizzazione rappresenta un rapporto di sottoinsieme tra un'entità padre e una o più entità figlie. Le figlie ereditano le proprietà comuni del padre e aggiungono quelle specifiche. La copertura è totale se ogni elemento del padre appartiene ad almeno una figlia, parziale nel caso contrario; è esclusiva se appartiene al massimo a una figlia, sovrapposta se può appartenere a più figlie."

## 5. Progettazione concettuale e analisi dei requisiti

### Quale problema risolve

I requisiti in linguaggio naturale sono incompleti, ambigui e a volte contraddittori. La progettazione concettuale li converte in una rappresentazione precisa e indipendente dall'implementazione prima che vengano prese decisioni implementative costose.

### Cos'è

La progettazione concettuale è il processo iterativo che parte dai requisiti applicativi validati e produce uno schema E/R completo con documentazione di supporto. L'analisi dei requisiti stabilisce dati, operazioni, vincoli, terminologia e aspettative di prestazione.

### Concetti chiave

- Raccogliere requisiti dal personale operativo, dai dirigenti, dai documenti, dai moduli, dalle normative e dai sistemi esistenti.
- Riformulare le risposte delle interviste, usare esempi concreti e casi limite, risolvere le contraddizioni e raffinare iterativamente.
- Una strategia pratica ibrida è: individuare i concetti principali → costruire uno schema scheletro → aggiungere le associazioni → raffinare attributi, identificatori, cardinalità, gerarchie e vincoli non grafici.
- Decidere entità vs attributo in base alla rilevanza nel dominio e al significato autonomo.
- Documentare lo schema con un dizionario dei dati, vincoli di integrità non esprimibili graficamente e regole di derivazione.
- Valutare **correttezza**, **completezza**, **minimalità** e **leggibilità**.

### Esempio

Per la prenotazione di esami medici, uno scheletro iniziale può contenere `Paziente`, `Ospedale`, `Reparto`, `Personale`, `Esame` e `Laboratorio`. Il raffinamento aggiunge poi identificazione debole, specializzazioni, vincoli di prenotazione e storico temporale.

**Risposta orale:**

> "La progettazione concettuale parte dai requisiti e produce uno schema Entità–Relazione indipendente dal DBMS. Prima si individuano i concetti principali e si costruisce uno schema scheletro; poi si aggiungono attributi, identificatori, cardinalità, gerarchie e vincoli. Il processo è iterativo, perché eventuali ambiguità o contraddizioni richiedono di tornare ai requisiti."

## 6. Gestione del tempo

### Quale problema risolve

Un'associazione binaria semplice non può distinguere eventi ripetuti tra gli stessi oggetti, e un attributo ordinario registra solo il valore corrente anziché la sua storia.

### Cos'è

Il tempo nel modello E/R si modella secondo la semantica e la granularità richieste. Può essere un'entità che partecipa a un'associazione n-aria, un attributo o parte dell'identificatore, oppure un intervallo inizio/fine per storicizzare un valore che cambia.

### Concetti chiave

- **Tempo dell'evento:** aggiungere un'entità temporale per distinguere le occorrenze, come `Acquisto(Cliente, Specie, Data)`.
- **Granularità:** modellare solo con la data aggrega o non può distinguere eventi nello stesso giorno.
- **Storico di un valore:** creare un'entità storica come `VoceListino(Specie, dataInizio, dataFine, prezzo)`.
- I vincoli di non sovrapposizione degli intervalli devono essere documentati e gestiti separatamente.

### Esempio

Un paziente non può prenotare lo stesso esame due volte nella stessa data. Si modella `Prenotazione` identificata da `(Paziente, Esame, Data)` e collegata separatamente a un laboratorio.

**Risposta orale:**

> "Il tempo si modella in base al significato del problema. Può essere un'entità in un'associazione ternaria per distinguere eventi ripetuti, può entrare nell'identificatore oppure può descrivere un intervallo con data di inizio e di fine. La granularità è importante: usando solo la data non posso distinguere due eventi avvenuti nello stesso giorno."

## 7. Ristrutturazione dello schema E/R

### Quale problema risolve

Lo schema E/R concettuale contiene costrutti — generalizzazioni, attributi multivalore, attributi composti e ridondanze documentate — che non si traducono direttamente o efficientemente in uno schema relazionale.

### Cos'è

La ristrutturazione è la prima fase della progettazione logica. Trasforma lo schema E/R semanticamente ricco in uno schema equivalente (o approssimato intenzionalmente) che usa costrutti direttamente traducibili in relazioni, documentando ogni vincolo perso.

### Concetti chiave

- **Ridondanze:** decidere se rimuovere un valore derivato o mantenerlo per le prestazioni in lettura. Mantenerlo aumenta i costi di aggiornamento e richiede un meccanismo di coerenza.
- **Generalizzazioni** — tre trasformazioni principali:
  - unire le figlie nel padre, aggiungere un discriminatore e rendere facoltativi attributi/associazioni delle figlie;
  - unire il padre nelle figlie, adatto solo con copertura totale e preferibilmente disgiunta;
  - mantenere tutte le entità e sostituire l'ereditarietà con associazioni 1:1 "is-a", usando identificazione esterna per le figlie.
- **Attributo multivalore:** sostituirlo con una nuova entità e associazione.
- **Attributo composto:** scomporlo in componenti ricercabili oppure mantenere un singolo valore scalare se i componenti non vengono mai interrogati separatamente.

### Esempio

`Medico.specializzazione(0,N)` diventa `Specializzazione(nome)` più `HaSpecializzazione(Medico, Specializzazione)`.

**Risposta orale:**

> "La ristrutturazione prepara lo schema E/R alla traduzione relazionale. Si eliminano le generalizzazioni, si trasformano gli attributi multivalore in nuove entità e si decide se mantenere le ridondanze. Ogni scelta può perdere parte dell'informazione concettuale, quindi i vincoli non più visibili devono essere documentati o applicati separatamente."

## 8. Progettazione logica e traduzione E/R-relazionale

### Quale problema risolve

Uno schema E/R non è direttamente eseguibile da un DBMS relazionale. La progettazione logica ne mappa i concetti e i vincoli in relazioni, chiavi, nullabilità e vincoli referenziali.

### Cos'è

La progettazione logica trasforma lo schema concettuale ristrutturato in uno schema espresso nel modello relazionale, senza ancora decidere file fisici o indici. La traduzione è in parte meccanica, ma la minimalità delle chiavi, l'opzionalità e il carico di lavoro richiedono giudizio.

### Concetti chiave

- **Entità:** creare una relazione contenente i suoi attributi scalari; l'identificatore scelto diventa chiave primaria; gli attributi facoltativi diventano nullable.
- **Entità debole:** includere la chiave completa del proprietario nella chiave primaria della relazione debole insieme al suo identificatore parziale.
- **Associazione N:N:** creare una relazione contenente le chiavi di entrambe le entità e gli attributi dell'associazione; le chiavi combinate formano normalmente la chiave primaria e ogni componente è una chiave esterna.
- **Associazione 1:N:** inserire la chiave primaria dell'entità dal lato "uno" come chiave esterna nella relazione dal lato "molti"; inserire lì anche gli attributi dell'associazione.
- **Associazione 1:1:** inserire la chiave di un'entità come FK UNIQUE nell'altra, preferibilmente dal lato con partecipazione totale.
- **Associazione ternaria/n-aria:** normalmente creare una nuova relazione con tutte le chiavi partecipanti più gli attributi dell'associazione.
- **Associazione ricorsiva:** usare nomi di colonna basati sui ruoli, come `id_supervisore` e `id_subordinato`.
- Ogni chiave migrata deve essere copiata completamente. Preferire chiavi candidate stabili, piccole e usate frequentemente.

### Esempio

Da `Studente -- Supera(voto) -- Corso` con cardinalità N:N:

```text
STUDENTE(matricola PK, nome, cognome)
CORSO(codice_corso PK, titolo)
SUPERA(
  matricola FK → STUDENTE.matricola,
  codice_corso FK → CORSO.codice_corso,
  voto,
  PK(matricola, codice_corso)
)
```

**Risposta orale:**

> "Nella progettazione logica lo schema E/R ristrutturato viene trasformato nel modello relazionale. Ogni entità diventa normalmente una tabella; un'associazione molti-a-molti genera una nuova tabella, mentre in una uno-a-molti la chiave del lato uno migra come chiave esterna nel lato molti. Gli identificatori diventano chiavi e le associazioni producono vincoli di integrità referenziale."

## 9. Schema relazionale

### Quale problema risolve

Serve un modello logico formale affinché i fatti memorizzati, gli stati legali e le operazioni abbiano una semantica precisa.

### Cos'è

Uno schema di relazione `R(A1, …, An)` definisce un nome di relazione e un insieme finito di attributi con domini. Un'istanza di relazione è un insieme finito di **tuple** su quegli attributi; pertanto le tuple duplicate non fanno parte del modello matematico e l'ordine delle tuple e delle colonne non ha significato semantico. Nella terminologia implementativa, una relazione è rappresentata come tabella, una tupla come riga e un attributo come colonna.

### Concetti chiave

- **Vincolo di dominio:** ogni valore di attributo deve appartenere al suo dominio dichiarato.
- **Superchiave:** un insieme di attributi che identifica univocamente le tuple.
- **Chiave candidata:** una superchiave minimale; nessun suo sottoinsieme proprio è ancora una superchiave.
- **Chiave primaria:** la chiave candidata scelta come identificatore principale. È unica e non può contenere NULL.
- **Chiave esterna:** attributi in una relazione i cui valori non nulli devono corrispondere a un valore di chiave candidata/primaria nella relazione referenziata, garantendo l'integrità referenziale.
- **Integrità dell'entità:** i valori della chiave primaria sono unici e non nulli.
- **Integrità referenziale:** un riferimento corrisponde a una chiave target esistente oppure è NULL quando l'associazione è facoltativa.
- Altri vincoli: `NOT NULL`, `UNIQUE`, `CHECK`, vincoli di dominio e vincoli aziendali.

### Esempio

`PRENOTAZIONE(id_paziente, codice_esame, data_esame, id_laboratorio, ora, costo)` può avere chiave primaria `(id_paziente, codice_esame, data_esame)`. Le chiavi esterne richiedono l'esistenza del paziente, dell'esame e del laboratorio.

**Risposta orale:**

> "Nel modello relazionale una relazione è un insieme di tuple definite sugli stessi attributi. La chiave candidata è una superchiave minimale, mentre la chiave primaria è quella scelta come identificatore principale. Le chiavi esterne e i vincoli di dominio, NOT NULL, UNIQUE e CHECK impediscono stati non validi della base di dati."

## 10. Normalizzazione e dipendenze funzionali

### Quale problema risolve

Mischiare concetti indipendenti in una relazione ripete fatti e crea anomalie di aggiornamento, inserimento e cancellazione.

### Cos'è

La normalizzazione è il processo di organizzazione di uno schema relazionale, usando dipendenze funzionali e chiavi, per ridurre la ridondanza dannosa e prevenire anomalie. Una dipendenza funzionale `X → Y` vale in uno schema quando, in ogni istanza legale, due tuple uguali su X sono uguali anche su Y; X determina quindi Y.

### Concetti chiave

- Le dipendenze funzionali sono vincoli semantici su tutti gli stati legali, non coincidenze osservate in una tabella campione.
- Una chiave candidata determina funzionalmente ogni attributo nella sua relazione.
- Un'**anomalia di aggiornamento** richiede di modificare più copie dello stesso fatto; un'**anomalia di inserimento** impedisce di registrare un fatto senza un altro non correlato; un'**anomalia di cancellazione** rimuove involontariamente un fatto insieme a un altro.
- La normalizzazione è un controllo di qualità, non un sostituto della modellazione concettuale.
- Una buona decomposizione deve essere **senza perdita**: la giunzione delle relazioni decomposte deve ricostruire esattamente la relazione originale.
- Preferire la conservazione delle dipendenze: le dipendenze funzionali originali dovrebbero restare verificabili sulle singole relazioni decomposte.

### Esempio

`RISULTATO(matricola, residenza, codice_corso, nome_corso, voto)` ha chiave `(matricola, codice_corso)` ma anche `matricola → residenza` e `codice_corso → nome_corso`. Si decompone in `STUDENTE(matricola, residenza)`, `CORSO(codice_corso, nome_corso)` e `RISULTATO(matricola, codice_corso, voto)`.

**Risposta orale:**

> "La normalizzazione organizza lo schema relazionale usando le dipendenze funzionali. Se X determina Y, due tuple uguali su X devono essere uguali anche su Y. Lo scopo è ridurre la ridondanza ed evitare anomalie di aggiornamento, inserimento e cancellazione; una decomposizione corretta deve essere senza perdita e possibilmente conservare le dipendenze."

## 11. Prima forma normale (1NF)

> **Integrazione:** la 1NF non è sviluppata formalmente nelle slide fornite.

### Definizione

Una relazione è in 1NF quando ogni tupla ha esattamente un valore dal dominio dichiarato per ogni attributo: non ci sono gruppi ripetuti né campi multivalore o annidati.

### Quale problema risolve

Elimina i gruppi ripetuti e rende ogni fatto indirizzabile tramite le normali operazioni relazionali. Non rimuove, da sola, la ridondanza causata dalle dipendenze funzionali.

### Esempio di violazione

```text
STUDENTE(matricola, nome, numeri_telefono)
(42, 'Zeku', {'333111', '333222'})
```

`numeri_telefono` contiene più valori in un campo.

### Come correggerla

Decomporre in `STUDENTE(matricola, nome)` e `TELEFONO_STUDENTE(matricola, numero_telefono)`, con chiave primaria `(matricola, numero_telefono)` e chiave esterna verso `STUDENTE`.

**Risposta orale:**

> "Una relazione è in prima forma normale quando ogni attributo contiene un solo valore del proprio dominio e non esistono gruppi ripetuti o campi multivalore. Per esempio, più numeri di telefono non devono essere inseriti nella stessa cella: si crea una tabella separata con una riga per ogni numero."

## 12. Seconda forma normale (2NF)

> **Integrazione:** la 2NF non è sviluppata formalmente nelle slide fornite.

### Definizione

Una relazione è in 2NF quando è in 1NF e ogni attributo non primo dipende **completamente da ogni chiave candidata**: nessun attributo non primo dipende da un sottoinsieme proprio di una chiave candidata. Un attributo primo appartiene ad almeno una chiave candidata.

### Quale problema risolve

Elimina la ridondanza da dipendenze parziali, che si verifica soprattutto quando una chiave candidata è composta. Una relazione le cui chiavi candidate sono tutte mono-attributo è automaticamente in 2NF.

### Esempio di violazione

```text
ISCRIZIONE(matricola, codice_corso, nome_studente, titolo_corso, voto)
PK(matricola, codice_corso)
matricola → nome_studente
codice_corso → titolo_corso
(matricola, codice_corso) → voto
```

`nome_studente` e `titolo_corso` dipendono solo da una parte della chiave composta.

### Come correggerla

Creare `STUDENTE(matricola, nome_studente)`, `CORSO(codice_corso, titolo_corso)` e `ISCRIZIONE(matricola, codice_corso, voto)`.

**Risposta orale:**

> "Una relazione è in seconda forma normale se è in prima forma normale e ogni attributo non primo dipende dall'intera chiave candidata, non solo da una sua parte. Il problema si presenta soprattutto con chiavi composte: i dati dello studente e del corso devono essere separati dalla tabella dell'iscrizione."

## 13. Terza forma normale (3NF)

> **Integrazione:** la 3NF non è sviluppata formalmente nelle slide fornite.

### Definizione

Una relazione è in 3NF quando è in 2NF e, per ogni dipendenza funzionale non banale `X → A`, X è una superchiave oppure A è un attributo primo. In modo informale, i fatti non-chiave non devono dipendere transitivamente da una chiave attraverso un altro fatto non-chiave.

### Quale problema risolve

Elimina la maggior parte della ridondanza da dipendenze transitive, pur ammettendo certe dipendenze che aiutano a conservare i vincoli e che la BCNF rifiuterebbe.

### Esempio di violazione

```text
IMPIEGATO(id_impiegato, codice_categoria, stipendio_categoria)
id_impiegato → codice_categoria
codice_categoria → stipendio_categoria
```

La chiave è `id_impiegato`, ma lo stipendio dipende transitivamente attraverso il non-chiave `codice_categoria`.

### Come correggerla

Creare `IMPIEGATO(id_impiegato, codice_categoria)` e `CATEGORIA(codice_categoria, stipendio_categoria)`.

**Risposta orale:**

> "Una relazione è in terza forma normale quando, per ogni dipendenza funzionale non banale X determina A, X è una superchiave oppure A è un attributo primo. In pratica si eliminano le dipendenze transitive degli attributi non chiave, per esempio separando la categoria contrattuale e il relativo stipendio dalla tabella degli impiegati."

## 14. Forma normale di Boyce-Codd (BCNF)

> **Dalle slide:** BCNF, anomalie, decomposizione senza perdita e conservazione delle dipendenze sono trattate esplicitamente.

### Definizione

Uno schema di relazione è in BCNF quando, per ogni dipendenza funzionale non banale `X → Y`, X è una superchiave. Equivalentemente, ogni determinante di una dipendenza non banale deve identificare una tupla.

### Quale problema risolve

La BCNF elimina la ridondanza causata da qualsiasi determinante che non sia una superchiave. È più restrittiva della 3NF perché la 3NF ammette anche `X → A` quando A è primo, anche se X non è superchiave.

### Esempio di violazione

Supponiamo che ogni materia abbia un docente, e ogni docente insegni una materia, ma uno studente frequenti più materie:

```text
FREQUENZA(id_studente, materia, docente)
chiavi candidate: (id_studente, materia), (id_studente, docente)
materia → docente
docente → materia
```

`materia` e `docente` non sono superchiavi, quindi entrambe le dipendenze violano la BCNF, anche se gli attributi a destra sono primi e lo schema può soddisfare la 3NF.

### Come correggerla

Decomporre in `INSEGNAMENTO(materia, docente)` e `FREQUENZA(id_studente, materia)`. Verificare la decomposizione senza perdita e i vincoli conservati prima di accettarla.

**Risposta orale:**

> "Una relazione è in forma normale di Boyce–Codd se, per ogni dipendenza funzionale non banale X determina Y, X è una superchiave. È una condizione più forte della terza forma normale, perché non ammette determinanti che non identifichino univocamente una tupla, anche quando l'attributo determinato è primo."

---

## Priorità di studio

### Must know

- **Modello relazionale e terminologia:** relazione, tupla, attributo, chiave candidata/primaria/esterna, e vincoli di integrità.

  **Risposta orale:**
  > "Il modello relazionale, proposto da Codd, rappresenta i dati mediante relazioni in senso matematico. Una relazione corrisponde a una tabella, una tupla a una riga e un attributo a una colonna. Chiavi e vincoli di integrità definiscono gli stati validi della base di dati."

- **Modello E/R:** entità, associazioni, attributi, identificatori, cardinalità minima/massima, e differenza tra partecipazione parziale e totale.

  **Risposta orale:**
  > "Il modello Entità–Relazione descrive il dominio a livello concettuale, prima delle tabelle. Le entità rappresentano classi di oggetti, le associazioni rappresentano legami logici e le cardinalità minima e massima esprimono obbligatorietà e molteplicità della partecipazione."

- **Identificazione esterna e generalizzazione:** perché le entità deboli hanno bisogno di un proprietario e differenza tra copertura totale/parziale ed esclusiva/sovrapposta.

  **Risposta orale:**
  > "Nell'identificazione esterna, l'identificatore di un'entità debole comprende anche l'identificatore di un'altra entità. Dal lato dell'entità debole l'associazione identificante deve avere cardinalità uno a uno obbligatoria. Una generalizzazione, invece, rappresenta un rapporto di sottoinsieme tra un'entità padre e le entità figlie."

- **Traduzione E/R-relazionale:** entità, 1:N, N:N, 1:1, associazioni ternarie ed entità deboli.

  **Risposta orale:**
  > "Nella progettazione logica ogni entità diventa normalmente una relazione. Un'associazione molti-a-molti genera una nuova tabella; in una uno-a-molti la chiave del lato uno migra come chiave esterna nel lato molti. Nell'identificazione esterna, la chiave del proprietario entra anche nella chiave primaria dell'entità debole."

- **Normalizzazione:** dipendenza funzionale, tre anomalie, 1NF–3NF, BCNF, e decomposizione senza perdita.

  **Risposta orale:**
  > "La normalizzazione organizza lo schema relazionale in base alle dipendenze funzionali, per ridurre la ridondanza ed evitare anomalie di inserimento, aggiornamento e cancellazione. Una decomposizione corretta deve essere senza perdita e, quando possibile, conservare le dipendenze."

### Should know

- Analisi dei requisiti, schema scheletro, raffinamento iterativo, dizionario dei dati e criteri di qualità.
- Modellazione temporale: eventi ripetuti, granularità, storico con inizio/fine e vincoli di non sovrapposizione.
- Le tre strategie per eliminare una generalizzazione e l'informazione che ciascuna può perdere.
- La differenza tra una chiave esterna ordinaria e una chiave esterna che è anche parte della chiave primaria di un'entità debole.

### Only if asked

- Associazioni ricorsive e di grado superiore, eliminazione di tabelle dominio a colonna singola, suddivisione di entità basata sul carico, separazione storico/corrente.
- Dimostrazioni dettagliate di giunzione senza perdita e sintesi che conserva le dipendenze.

---

## Fonti

- `materials/informatica/Basi di dati/01 Progettazione di basi di dati.pdf`
- `materials/informatica/Basi di dati/02 Modellazione concettuale con il modello ER.pdf`
- `materials/informatica/Basi di dati/03 Identificazione Esterna e Generalizzazione.pdf`
- `materials/informatica/Basi di dati/04 Prog. concettuale e analisi requisiti.pdf`
- `materials/informatica/Basi di dati/05 Modellazione concettuale e gestione del tempo.pdf`
- `materials/informatica/Basi di dati/06 Ristrutturazione e modello relazionale.pdf`
- `materials/informatica/Basi di dati/07 Esercizio sulle specie di piante.pdf`
- `materials/informatica/Basi di dati/08 Progettazione logica relazionale.pdf`
- `materials/informatica/Basi di dati/09 Progettazione logica relazionale.pdf`
- `materials/informatica/Basi di dati/10 Normalizzazione.pdf`
- Teoria accademica standard sui database per le integrazioni esplicitamente indicate su servizi DBMS, terminologia di integrità, 1NF, 2NF e 3NF.
