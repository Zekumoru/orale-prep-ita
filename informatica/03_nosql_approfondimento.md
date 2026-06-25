# NoSQL — Approfondimento

> **Confine delle fonti.** Il PDF `SQL_NoSQL_Evoluzione_Architetturale.pdf` fornisce la narrazione architetturale: fondamenti relazionali, scale-up vs scale-out, join distribuiti, denormalizzazione, CAP, ACID vs BASE, le quattro famiglie NoSQL, progettazione guidata dal carico e persistenza poliglotta. Modelli specifici dei database, sintassi dei comandi e note di precisione sono integrati da conoscenza standard NoSQL.

## Panoramica

### Cosa significa NoSQL

NoSQL si espande comunemente come **"Not Only SQL"**, non semplicemente "No SQL." Indica una famiglia ampia di sistemi di database che non usano il modello relazionale come unico o principale modello di dati. Il termine non identifica un linguaggio o un'architettura unica: i documenti MongoDB, le voci key-value di Redis, le righe ampie di Cassandra e i grafi di Neo4j hanno strutture, meccanismi di query e opzioni di consistenza differenti.

Una distinzione precisa è importante:

- SQL è un linguaggio di query associato principalmente ai DBMS relazionali.
- Il modello relazionale è un modello matematico di dati basato su relazioni, tuple, attributi, chiavi e algebra relazionale.
- I prodotti NoSQL usano modelli di dati non relazionali; alcuni possono comunque fornire linguaggi di query simili a SQL.

### Perché esiste il NoSQL

I sistemi relazionali sono forti per dati strutturati, vincoli di integrità, join e transazioni. A scala internet molto grande, però, alcuni carichi di lavoro richiedono compromessi diversi:

- **Scalabilità orizzontale:** distribuire dati e traffico su molte macchine invece di affidarsi solo a un singolo server più grande.
- **Struttura flessibile/in evoluzione:** memorizzare record i cui campi differiscono o cambiano rapidamente senza migrare una forma di tabella globale rigida per ogni variazione.
- **Accesso orientato all'aggregato:** leggere o scrivere un oggetto completo — come una voce di catalogo o un profilo utente — senza ricostruirlo attraverso molti join.
- **Alto throughput di scrittura e distribuzione geografica:** accettare carichi massicci di eventi, telemetria, sessioni o feed vicino ai loro utenti.
- **Disponibilità sotto guasti:** continuare a servire operazioni selezionate quando nodi o collegamenti di rete si guastano, a volte accettando dati temporaneamente non aggiornati.

Le slide descrivono i join distribuiti come costosi perché il DBMS potrebbe spostare grandi insiemi di dati intermedi attraverso la rete. Molti sistemi NoSQL quindi **denormalizzano**: duplicano o annidano intenzionalmente i dati così che la query comune possa essere servita localmente. Questo migliora un percorso di accesso scelto ma rende più complessi aggiornamenti e gestione della consistenza.

Due correzioni di precisione importanti per una risposta orale:

1. I database relazionali non sono intrinsecamente limitati alla scalabilità verticale; sistemi relazionali moderni e distribuiti possono usare replicazione, partizionamento e architetture orizzontali. I sistemi NoSQL spesso rendono lo scale-out e il design partition-aware più centrali o più facili per i loro carichi target.
2. "Schema flessibile" non significa "nessuno schema." Ogni applicazione ha una struttura attesa. Lo schema può essere applicato dal codice applicativo, dalla validazione del database o da convenzioni anziché da una singola definizione di tabella fissa.

### Quando il NoSQL è meglio del relazionale

Il NoSQL è spesso più adatto quando il pattern di accesso dominante è noto e una di queste condizioni è centrale:

- un catalogo o profilo viene letto naturalmente come un aggregato annidato;
- lookup di cache/sessione richiedono latenza estremamente bassa per chiave;
- telemetria e log richiedono scritture distribuite sostenute per partizione e tempo;
- l'attraversamento di relazioni a lunghezza variabile è la query principale, come nei grafi di frode o raccomandazioni;
- i record variano sostanzialmente e la loro forma evolve spesso;
- il servizio deve partizionare i dati su molti nodi e tollerare guasti parziali.

"Meglio" significa meglio per quel carico di lavoro e le sue garanzie richieste — non universalmente più moderno o più potente.

### Quando il relazionale è ancora meglio

Un DBMS relazionale è generalmente preferibile quando:

- transazioni ACID multi-riga e vincoli forti di integrità sono centrali, come in un libro contabile;
- il dominio ha entità stabili e strutturate con associazioni ben definite;
- join complessi e report ad-hoc imprevedibili sono frequenti;
- eliminare i fatti duplicati è più importante che ottimizzare un singolo pattern di lettura fisso;
- il team ha bisogno di strumenti SQL maturi, reportistica e semantica standardizzata.

La progettazione relazionale memorizza i fatti indipendenti una volta e ricostruisce le viste attraverso i join. Il NoSQL spesso memorizza i dati nella forma richiesta da letture specifiche. La scelta corretta parte da consistenza, pattern di accesso, scala e requisiti di tolleranza ai guasti.

**Risposta orale:**

> "NoSQL significa comunemente Not Only SQL e comprende diversi modelli non relazionali. Questi database sono nati per esigenze come scalabilità orizzontale, dati con struttura variabile e grandi sistemi distribuiti. Non sono migliori del modello relazionale in assoluto: sono adatti quando il loro modello corrisponde al carico applicativo, mentre il relazionale resta preferibile per vincoli forti, transazioni complesse, join e interrogazioni ad hoc."

### Compromessi nei sistemi distribuiti: CAP, ACID e BASE

Il **teorema CAP** afferma che quando una partizione di rete impedisce a parti di un sistema distribuito di comunicare, il sistema non può garantire simultaneamente entrambe:

- **Consistenza (C):** ogni lettura riuscita osserva la scrittura riuscita più recente, o un errore — non semplicemente "dati validi" nel senso ACID.
- **Disponibilità (A):** ogni richiesta a un nodo non guasto riceve una risposta non-errore, anche se potrebbe non contenere il valore più recente.

**Tolleranza alla partizione (P)** significa che il sistema continua a operare secondo le garanzie scelte nonostante messaggi persi o ritardati tra gruppi di nodi. In un sistema realmente distribuito, le partizioni vanno anticipate; durante una partizione, il design sceglie se particolari operazioni rifiutano/ritardano richieste per preservare C o rispondono per preservare A. "Scegli due su tre" è un aiuto mnemonico, ma questa formulazione specifica per la partizione è più precisa.

**ACID** descrive le garanzie transazionali: atomicità, consistenza, isolamento e durabilità. **BASE** è uno stile informale contrastante — Basically Available, Soft state, Eventual consistency — usato da alcuni sistemi distribuiti. La consistenza eventuale significa che, se gli aggiornamenti cessano e la comunicazione riprende, le repliche convergono nel tempo. Non significa che ogni database NoSQL sia eventualmente consistente: molti espongono consistenza regolabile o forte, e diversi supportano transazioni.

**Risposta orale:**

> "Il teorema CAP riguarda i sistemi distribuiti durante una partizione di rete. In quella situazione non si possono garantire contemporaneamente coerenza forte e disponibilità per tutte le operazioni coinvolte: il sistema deve scegliere se rifiutare o ritardare alcune richieste, oppure rispondere accettando dati potenzialmente non aggiornati. Questo non significa che ogni database scelga sempre soltanto due lettere."

## Database documentale

### Perché esiste

Molte applicazioni manipolano aggregati i cui campi sono annidati, facoltativi o cambiano insieme: profili, prodotti di catalogo, articoli, moduli e contenuti. Dividere ogni componente annidato in tabelle separate può richiedere più join e migrazioni per ogni variazione strutturale.

### Cos'è

Un database documentale memorizza documenti auto-contenuti, normalmente raggruppati in collezioni e indirizzati da un identificatore. I documenti contengono coppie campo/valore, oggetti annidati e array. MongoDB memorizza **BSON** (Binary JSON), una rappresentazione binaria dei documenti che aggiunge tipi come date, identificatori oggetto, decimali e dati binari oltre al JSON semplice.

MongoDB è a schema flessibile: documenti nella stessa collezione possono avere campi diversi, anche se i sistemi in produzione normalmente applicano uno schema applicativo e possono configurare la validazione della collezione. Un buon confine del documento è un **aggregato** i cui dati vengono normalmente letti e aggiornati insieme.

MongoDB fornisce atomicità per la scrittura di un singolo documento. Supporta anche transazioni multi-documento, ma l'embedding dei dati correlati spesso evita di averne bisogno. L'embedding non è sempre corretto: dati frequentemente condivisi, aggiornati indipendentemente o illimitati possono essere meglio referenziati.

### Cosa risolve

- Recupera un aggregato annidato senza molteplici join relazionali.
- Permette a campi facoltativi e specifici di sottotipi di coesistere naturalmente.
- Evolve la forma del documento in modo incrementale.
- Co-localizza valori che vengono normalmente aggiornati atomicamente.
- Supporta indici, filtri, pipeline di aggregazione, replicazione e sharding su carichi orientati ai documenti.

### Esempi reali

- **MongoDB:** database documentale general-purpose noto per documenti BSON, indici secondari, pipeline di aggregazione, replica set e sharding.
- **Couchbase:** database documentale/key-value JSON distribuito, spesso usato per applicazioni operative a bassa latenza.

### Esempio di dati

```javascript
{
  _id: ObjectId("..."),
  matricola: "5B-17",
  nome: { primo: "Zeku", cognome: "M." },
  dataEsame: ISODate("2026-06-25T08:30:00Z"),
  materie: ["Informatica", "Italiano", "Storia"],
  esperienzaLavorativa: [
    {
      azienda: "Example Software",
      ruolo: "Sviluppatore",
      tecnologie: ["TypeScript", "MySQL"],
      da: ISODate("2024-06-01T00:00:00Z")
    }
  ],
  istruzione: {
    scuola: "Istituto Tecnico",
    indirizzo: "Informatica",
    annoDiplomaPrevisto: 2026
  },
  educazioneCivica: {
    temi: ["cittadinanza digitale", "protezione dati"],
    oreCompletate: 12
  }
}
```

I valori annidati fanno parte di un unico aggregato profilo-studente. Gli array preservano esperienze e temi multipli senza codificare valori separati da virgola.

### Uso con codice

Eseguire questi comandi in `mongosh`:

```javascript
use maturita_orale

// CREATE: inserire un documento BSON.
db.studenti.insertOne({
  matricola: "5B-17",
  nome: { primo: "Zeku", cognome: "M." },
  classe: "5B INF",
  materie: ["Informatica", "Italiano"],
  istruzione: { annoDiplomaPrevisto: 2026 },
  educazioneCivica: { oreCompletate: 12 }
})

// READ: proiettare solo campi selezionati e filtrare un campo annidato.
db.studenti.find(
  { "istruzione.annoDiplomaPrevisto": 2026 },
  { _id: 0, matricola: 1, nome: 1, classe: 1 }
)

// UPDATE: modificare un valore annidato e aggiungere a un array atomicamente.
db.studenti.updateOne(
  { matricola: "5B-17" },
  {
    $set: { "educazioneCivica.oreCompletate": 14 },
    $addToSet: { materie: "Storia" }
  }
)

// DELETE: cancellare al massimo un documento corrispondente.
db.studenti.deleteOne({ matricola: "TEMP-1" })

// AGGREGATE: scomporre un array, raggruppare, ordinare.
db.studenti.aggregate([
  { $unwind: "$materie" },
  { $group: { _id: "$materie", conteggioStudenti: { $sum: 1 } } },
  { $sort: { conteggioStudenti: -1, _id: 1 } }
])
```

La pipeline di aggregazione passa i documenti attraverso fasi ordinate. Le fasi comuni includono `$match` (filtro), `$project` (riforma), `$unwind` (un output per elemento dell'array), `$group` (aggregazione) e `$sort`.

### Scelte di progettazione MongoDB da spiegare

- **Embed** quando i dati figli appartengono a un aggregato, sono limitati e vengono normalmente letti/aggiornati con il padre.
- **Reference** quando i dati sono condivisi da molti documenti, crescono senza un limite pratico o hanno un ciclo di vita indipendente.
- Aggiungere indici per i pattern di query reali, non per ogni campo.
- La duplicazione sposta il costo dalle letture alle scritture. Se un nome di scuola è copiato in migliaia di documenti, rinominare la scuola richiede un aggiornamento multi-documento.
- I documenti flessibili non eliminano la validazione. MongoDB supporta validatori `$jsonSchema`.

### Demo pratica: MongoDB in CLI

La seguente è una demo coerente per `mongosh`.

#### 1. Creare e selezionare un database

```javascript
use maturita_orale_demo
```

MongoDB crea il database fisicamente quando viene creata la prima collezione o il primo documento.

#### 2. Creare una collezione con validazione base

```javascript
db.createCollection("studenti", {
  validator: {
    $jsonSchema: {
      bsonType: "object",
      required: ["matricola", "nome", "classe", "dataEsame"],
      properties: {
        matricola: { bsonType: "string" },
        nome: {
          bsonType: "object",
          required: ["primo", "cognome"],
          properties: {
            primo: { bsonType: "string" },
            cognome: { bsonType: "string" }
          }
        },
        classe: { bsonType: "string" },
        dataEsame: { bsonType: "date" },
        materie: {
          bsonType: "array",
          items: { bsonType: "string" }
        },
        esperienzaLavorativa: { bsonType: "array" },
        educazioneCivica: { bsonType: "object" }
      }
    }
  },
  validationLevel: "strict",
  validationAction: "error"
})

db.studenti.createIndex({ matricola: 1 }, { unique: true })
```

#### 3. Inserire documenti

```javascript
db.studenti.insertOne({
  matricola: "5B-17",
  nome: { primo: "Zeku", cognome: "M." },
  classe: "5B INF",
  dataEsame: ISODate("2026-06-25T08:30:00Z"),
  materie: ["Informatica", "Italiano", "Storia"],
  esperienzaLavorativa: [
    {
      azienda: "Example Software",
      ruolo: "Sviluppatore",
      tecnologie: ["TypeScript", "MySQL"],
      ore: 160
    }
  ],
  istruzione: {
    scuola: "Istituto Tecnico",
    specializzazione: "Informatica",
    annoDiplomaPrevisto: 2026
  },
  educazioneCivica: {
    temi: ["cittadinanza digitale", "protezione dati"],
    oreCompletate: 12
  },
  preparazione: {
    guideCompletate: 3,
    stato: "in corso"
  }
})

db.studenti.insertOne({
  matricola: "5B-18",
  nome: { primo: "Giulia", cognome: "Rossi" },
  classe: "5B INF",
  dataEsame: ISODate("2026-06-25T09:15:00Z"),
  materie: ["Informatica", "Inglese"],
  esperienzaLavorativa: [],
  istruzione: {
    scuola: "Istituto Tecnico",
    specializzazione: "Informatica",
    annoDiplomaPrevisto: 2026
  },
  educazioneCivica: {
    temi: ["istituzioni europee"],
    oreCompletate: 10
  },
  preparazione: {
    guideCompletate: 2,
    stato: "revisione"
  }
})

db.studenti.insertOne({
  matricola: "TEMP-1",
  nome: { primo: "Temporaneo", cognome: "Studente" },
  classe: "5B INF",
  dataEsame: ISODate("2026-06-25T10:00:00Z")
})
```

#### 4. Query con filtri, array e proiezione

```javascript
// Uguaglianza su un campo scalare.
db.studenti.find({ classe: "5B INF" })

// Trovare un valore in un array; restituire solo campi selezionati.
db.studenti.find(
  { materie: "Informatica" },
  { _id: 0, matricola: 1, nome: 1, materie: 1 }
)

// Filtrare un campo numerico annidato.
db.studenti.find(
  { "educazioneCivica.oreCompletate": { $gte: 12 } },
  { _id: 0, matricola: 1, "educazioneCivica.oreCompletate": 1 }
)

// Trovare un valore dentro oggetti in un array.
db.studenti.find(
  { "esperienzaLavorativa.tecnologie": "MySQL" },
  { _id: 0, matricola: 1, esperienzaLavorativa: 1 }
)
```

#### 5. Aggiornare un documento

```javascript
db.studenti.updateOne(
  { matricola: "5B-17" },
  {
    $set: {
      "preparazione.stato": "pronto",
      "educazioneCivica.oreCompletate": 14
    },
    $inc: { "preparazione.guideCompletate": 1 },
    $push: {
      esperienzaLavorativa: {
        azienda: "Laboratorio Scolastico",
        ruolo: "Tutor tra pari",
        tecnologie: ["MongoDB"],
        ore: 8
      }
    }
  }
)
```

#### 6. Cancellare un documento

```javascript
db.studenti.deleteOne({ matricola: "TEMP-1" })
```

#### 7. Eseguire un'aggregazione

```javascript
db.studenti.aggregate([
  { $match: { materie: "Informatica" } },
  {
    $group: {
      _id: "$classe",
      studenti: { $sum: 1 },
      mediaOreCiviche: { $avg: "$educazioneCivica.oreCompletate" }
    }
  },
  { $sort: { studenti: -1 } }
])
```

Prima filtra gli studenti rilevanti, poi li raggruppa per classe e calcola conteggio e media. In un database relazionale lo stesso risultato richiederebbe normalmente join/aggregazioni su tabelle normalizzate; in MongoDB opera su campi incorporati in ogni aggregato studente.

**Risposta orale:**

> "MongoDB è un database documentale che memorizza documenti BSON, cioè strutture simili a JSON ma con tipi aggiuntivi. Un documento può contenere oggetti annidati e array, quindi è utile per dati che vengono letti insieme come un unico aggregato. Con insertOne, find, updateOne e deleteOne si eseguono le operazioni CRUD, mentre aggregate costruisce una pipeline di elaborazione. Lo schema è flessibile, ma non assente: può essere validato dal database e dall'applicazione."

## Database key-value

### Perché esiste

Alcuni carichi di lavoro richiedono solo un'operazione: data una chiave esatta, recuperare o aggiornare il suo valore il più velocemente possibile. Analizzare uno schema relazionale o eseguire join è overhead non necessario per cache, sessioni, rate limit e contatori.

### Cos'è

Un database key-value memorizza una mappatura da una chiave univoca a un valore opaco o tipizzato. La chiave è il percorso di accesso principale. Redis è un data-structure store in memoria: i valori possono essere stringhe, hash, liste, set, sorted set, stream e altre strutture, con persistenza e replicazione opzionali.

### Cosa risolve

- Accesso a latenza molto bassa per chiave esatta.
- Cache e dati di sessione con scadenza tramite TTL.
- Contatori atomici e operazioni compatte su strutture dati lato server.
- Riduzione del carico su un database primario più lento.

### Esempi reali

- **Redis:** strutture dati in memoria, caching, sessioni, contatori, code, pub/sub e stream.
- **Amazon DynamoDB:** database distribuito key-value/documentale gestito, progettato per scala prevedibile e accesso per partition key.

### Esempio di dati

```text
session:9f82a1  → "{\"userId\":42,\"ruolo\":\"studente\"}"
pagina:home:visite → "10531"
studente:5B-17 → hash { nome: "Zeku", classe: "5B INF" }
```

### Uso con codice

Eseguire in `redis-cli`:

```text
# Valore stringa con scadenza di 30 minuti.
SET session:9f82a1 '{"userId":42,"ruolo":"studente"}' EX 1800
GET session:9f82a1

# Modificare o controllare la scadenza.
EXPIRE session:9f82a1 3600
TTL session:9f82a1

# Memorizzare campi strutturati in un hash Redis.
HSET studente:5B-17 nome "Zeku" classe "5B INF" stato "pronto"
HGET studente:5B-17 stato
HGETALL studente:5B-17

# Contatore atomico.
SET orale:visite 0
INCR orale:visite
INCR orale:visite
GET orale:visite

# Cancellare una chiave.
DEL session:9f82a1
```

`EXPIRE` associa un TTL a una chiave; trascorso il tempo, Redis rimuove la chiave. Una cache deve quindi tollerare i miss e ricostruire i dati dalla fonte autorevole.

**Risposta orale:**

> "Un database key-value associa una chiave univoca a un valore. Redis conserva strutture dati principalmente in memoria e permette operazioni molto rapide tramite la chiave. È adatto a cache, sessioni, contatori e dati con scadenza, usando comandi come SET, GET, HSET ed EXPIRE. Non sostituisce automaticamente il database principale, perché una cache deve poter essere ricostruita in caso di perdita o scadenza dei dati."

## Database wide-column

### Perché esiste

Grandi carichi di scrittura distribuiti — telemetria, log, messaggi e serie temporali — richiedono partizionamento prevedibile, alta disponibilità e letture efficienti per range all'interno di un pattern di accesso noto. I join arbitrari sono meno importanti delle scritture sostenute e della località per partition key.

### Cos'è

Un database wide-column memorizza righe in tabelle distribuite organizzate attorno a partition key e clustering column. In Cassandra, la **partition key** determina quali nodi memorizzano una partizione di righe; le **clustering column** ordinano le righe all'interno di quella partizione. Le righe possono essere sparse, e le tabelle vengono progettate a partire dalle query che devono rispondere.

"Column family" non significa una normale tabella relazionale memorizzata per colonna. La tabella logica di Cassandra raggruppa righe partizionate e ordinate, mentre la sua architettura di storage e distribuita è progettata per scritture scale-out e disponibilità replicata.

### Cosa risolve

- Distribuisce scritture ad alto volume su un cluster.
- Legge una partizione limitata in modo efficiente, spesso in ordine di clustering key.
- Replica i dati su più nodi e può esporre consistenza regolabile per operazione.
- Memorizza dati di serie temporali o log senza un singolo collo di bottiglia di scrittura centralizzato.

### Esempi reali

- **Apache Cassandra:** database wide-column distribuito, peer-to-peer, noto per alto throughput di scrittura, tolleranza alle partizioni, replicazione e consistenza regolabile.
- **Apache HBase:** wide-column store costruito sull'ecosistema Hadoop e modellato sul Bigtable di Google.

### Esempio di dati

```text
Partition key: (id_dispositivo = 'lab-7', giorno = 2026-06-24)

orario_evento                   temperatura  umidita
2026-06-24 08:00:00+0000           22.4        45
2026-06-24 08:05:00+0000           22.6        44
2026-06-24 08:10:00+0000           22.8        44
```

Tutte e tre le letture sono co-localizzate in una partizione dispositivo/giorno e ordinate per `orario_evento`.

### Uso con codice

Eseguire in `cqlsh`:

```sql
CREATE KEYSPACE IF NOT EXISTS demo_orale
WITH replication = {
  'class': 'SimpleStrategy',
  'replication_factor': 1
};

USE demo_orale;

CREATE TABLE IF NOT EXISTS lettura_sensore_per_dispositivo_giorno (
    id_dispositivo text,
    giorno date,
    orario_evento timestamp,
    temperatura decimal,
    umidita int,
    PRIMARY KEY ((id_dispositivo, giorno), orario_evento)
) WITH CLUSTERING ORDER BY (orario_evento DESC);

INSERT INTO lettura_sensore_per_dispositivo_giorno
    (id_dispositivo, giorno, orario_evento, temperatura, umidita)
VALUES
    ('lab-7', '2026-06-24', '2026-06-24T08:00:00Z', 22.4, 45);

INSERT INTO lettura_sensore_per_dispositivo_giorno
    (id_dispositivo, giorno, orario_evento, temperatura, umidita)
VALUES
    ('lab-7', '2026-06-24', '2026-06-24T08:05:00Z', 22.6, 44);

SELECT orario_evento, temperatura, umidita
FROM lettura_sensore_per_dispositivo_giorno
WHERE id_dispositivo = 'lab-7'
  AND giorno = '2026-06-24'
  AND orario_evento >= '2026-06-24T08:00:00Z';
```

La doppia parentesi in `PRIMARY KEY ((id_dispositivo, giorno), orario_evento)` rende `(id_dispositivo, giorno)` la partition key composta e `orario_evento` la clustering column. La query fornisce la partition key completa, così Cassandra può instraderla direttamente.

**Risposta orale:**

> "Cassandra è un database wide-column distribuito, progettato per grandi volumi di scritture e per la scalabilità orizzontale. La partition key determina su quali nodi viene memorizzata una partizione, mentre le clustering key ordinano i dati all'interno della partizione. Le tabelle si progettano partendo dalle query previste: per questo la denormalizzazione è normale e non si usano join relazionali arbitrari."

## Database a grafo

### Perché esiste

Alcune domande sono dominate non da record isolati ma da percorsi di lunghezza sconosciuta: amici di amici, dispositivi condivisi nelle frodi, catene di dipendenze e prodotti collegati attraverso il comportamento degli utenti. Self-join ripetuti diventano scomodi e costosi al variare della profondità del percorso.

### Cos'è

Un database a grafi di proprietà rappresenta **nodi** (entità), **relazioni** tipizzate e dirette (archi), e proprietà su entrambi. Neo4j usa Cypher, un linguaggio dichiarativo di pattern-matching in cui le forme del grafo si scrivono con pattern di nodi e relazioni.

Le relazioni sono elementi di prima classe memorizzati, non semplicemente valori di chiavi esterne ricostruiti al momento della query. Questo supporta attraversamenti da nodi di partenza noti attraverso l'adiacenza rilevante.

### Cosa risolve

- Query su relazioni a profondità variabile e basate su pattern.
- Raccomandazioni basate su percorsi condivisi.
- Analisi di anelli di frode e collegamenti di identità.
- Grafi sociali, di rete, di dipendenze e di conoscenza.

### Esempi reali

- **Neo4j:** database a grafi di proprietà nativo, noto per Cypher e l'attraversamento interattivo dei grafi.
- **Amazon Neptune:** database a grafi gestito che supporta carichi di lavoro a grafi di proprietà e RDF.

### Esempio di dati

```text
(zeku:Studente {matricola: '5B-17'})
    -[:STUDIA {priorita: 'alta'}]->
(informatica:Materia {nome: 'Informatica'})

(giulia:Studente)-[:STUDIA]->(informatica)
(zeku)-[:CONOSCE {dal: 2023}]->(giulia)
```

### Uso con codice

Eseguire nel Browser Neo4j o `cypher-shell`:

```cypher
CREATE (zeku:Studente {
  matricola: '5B-17',
  nome: 'Zeku'
});

CREATE (giulia:Studente {
  matricola: '5B-18',
  nome: 'Giulia'
});

CREATE (informatica:Materia {
  codice: 'INF',
  nome: 'Informatica'
});

MATCH (z:Studente {matricola: '5B-17'}),
      (g:Studente {matricola: '5B-18'}),
      (m:Materia {codice: 'INF'})
CREATE (z)-[:CONOSCE {dal: 2023}]->(g),
       (z)-[:STUDIA {priorita: 'alta'}]->(m),
       (g)-[:STUDIA {priorita: 'media'}]->(m);

MATCH (studente:Studente)-[r:STUDIA]->(materia:Materia)
WHERE r.priorita = 'alta'
RETURN studente.nome AS studente,
       materia.nome AS materia,
       r.priorita AS priorita;

// Raccomandare materie studiate da persone che Zeku conosce ma non ancora da Zeku.
MATCH (z:Studente {matricola: '5B-17'})-[:CONOSCE]->
      (:Studente)-[:STUDIA]->(consigliata:Materia)
WHERE NOT (z)-[:STUDIA]->(consigliata)
RETURN DISTINCT consigliata.nome AS raccomandazione;
```

`MATCH` descrive un pattern nel grafo, `WHERE` filtra i percorsi trovati e `RETURN` proietta il risultato.

**Risposta orale:**

> "Un database a grafo rappresenta nodi, relazioni tipizzate e proprietà. In Neo4j le relazioni sono elementi di prima classe e Cypher permette di descrivere i percorsi con MATCH, filtrarli con WHERE e restituire i risultati con RETURN. Questo modello è utile quando il problema principale è attraversare connessioni di lunghezza variabile, per esempio nei social network, nelle raccomandazioni o nel rilevamento delle frodi."

## Una piattaforma scolastica, quattro modelli diversi

Le quattro famiglie si distinguono più facilmente applicandole allo stesso sistema. Supponiamo che una piattaforma scolastica abbia bisogno di profili studente, sessioni di login, telemetria dei dispositivi e collegamenti tra argomenti.

### Vista documentale

MongoDB potrebbe memorizzare un profilo per studente, incorporando preferenze di contatto, esperienze lavorative e le materie scelte per l'orale. L'operazione principale è "carica o aggiorna il profilo completo di questo studente."

### Vista key-value

Redis potrebbe memorizzare `session:<token> → dati utente` con TTL di 30 minuti e `studente:<id>:conteggio_login → intero`. Questi valori sono derivati o di breve durata.

### Vista wide-column

Cassandra potrebbe memorizzare eventi dei browser o dei dispositivi di laboratorio partizionati per `(id_dispositivo, giorno)` e ordinati per orario dell'evento. La query è progettata in anticipo: "dammi le letture di questo dispositivo per questo giorno e intervallo orario."

### Vista a grafo

Neo4j potrebbe collegare nodi `Studente`, `Argomento`, `Progetto` e `Competenza`. Potrebbe rispondere a "quali argomenti sono collegati a competenze usate in progetti completati dai compagni?" attraverso pattern di percorso.

### Conclusione architetturale

Questi non sono quattro sintassi di memorizzazione intercambiabili per lo stesso schema. Ogni modello cambia cosa è locale, cosa è duplicato, cosa può essere vincolato direttamente e quale query è economica. Una piattaforma realistica potrebbe tenere iscrizioni e voti autorevoli in MySQL, profili in MongoDB solo se la loro variabilità lo giustifica, sessioni in Redis, telemetria in Cassandra solo a scala sufficiente, e raccomandazioni in Neo4j solo se l'attraversamento del grafo fornisce valore misurabile.

## Trappole comuni nell'esame orale

- **"NoSQL non ha schema."** Sbagliato. Spesso ha uno schema flessibile o implicito; la validazione e le aspettative dell'applicazione definiscono comunque i documenti o le righe legali.
- **"NoSQL non può fare transazioni."** Sbagliato. Le capacità variano: MongoDB supporta transazioni multi-documento, Redis ha meccanismi di transazione/comandi atomici, Cassandra offre operazioni condizionali, e i DBMS a grafo comunemente forniscono transazioni ACID.
- **"Relazionale significa che le tabelle sono collegate."** Impreciso. Significa che il database segue il modello relazionale, dove una relazione è un insieme di tuple.
- **"La denormalizzazione è un errore."** Non sempre. Nel NoSQL è spesso un'ottimizzazione intenzionale per un percorso di accesso noto, ma i fatti duplicati necessitano di una strategia di aggiornamento.
- **"La consistenza eventuale significa dati casuali o permanentemente sbagliati."** Sbagliato. Descrive la convergenza delle repliche quando aggiornamenti e partizioni cessano.
- **"CAP dice che ogni database sceglie permanentemente solo due lettere."** Impreciso. La scelta consistenza-vs-disponibilità diventa inevitabile per le operazioni interessate da una partizione di rete.
- **"MongoDB memorizza JSON."** Vicino ma incompleto. Presenta documenti simili a JSON e memorizza BSON, che ha tipi di dato aggiuntivi.
- **"Cassandra è buono per query arbitrarie perché ha CQL."** Sbagliato. CQL sembra simile a SQL, ma l'accesso efficiente in Cassandra è governato da partition e clustering key, non da join relazionali.

## SQL vs NoSQL — come scegliere

| Fattore decisionale | Relazionale / SQL | Tendenza NoSQL |
|---|---|---|
| Modello primario | Relazioni: insiemi di tuple su attributi | Documenti, voci key-value, righe ampie o grafi |
| Schema | Schemi di relazione e vincoli espliciti | Spesso flessibile o guidato dall'applicazione/query; la validazione resta necessaria |
| Relazioni | Chiavi esterne e join; eccellente per fatti strutturati e riutilizzabili | Embedding/duplicazione, accesso locale alla partizione, o archi di grafo di prima classe |
| Transazioni | ACID multi-riga/multi-tabella maturo è un punto di forza centrale | Varia per prodotto; può essere single-item, multi-item, regolabile o pienamente transazionale |
| Scala | Opzioni verticali e orizzontali; join/transazioni distribuiti aggiungono costo | Molti prodotti sono costruiti attorno al partizionamento e allo scale-out fin dall'inizio |
| Stile di query | SQL ad-hoc forte, join e reportistica | Di solito ottimizzato per percorsi di accesso noti o attraversamento specifico del modello |
| Ridondanza | La normalizzazione normalmente memorizza ogni fatto una volta | La denormalizzazione è spesso intenzionale per ottimizzare letture/scritture |
| Migliori esempi | Libro contabile, ERP, prenotazioni, amministrazione strutturata | Profili/cataloghi, cache/sessioni, telemetria/log, grafi di frode/social |

### Un processo decisionale difendibile

1. Identificare l'aggregato o i fatti e le query/scritture esatte che dominano.
2. Definire consistenza e confini transazionali: quali fatti devono cambiare atomicamente?
3. Stimare volume dei dati, throughput, latenza, distribuzione geografica e comportamento ai guasti.
4. Determinare se i join sono centrali e imprevedibili o se l'accesso è principalmente per chiave/percorso noto.
5. Selezionare prima il modello di dati, poi un prodotto le cui proprietà operative il team possa gestire.

### Persistenza poliglotta

Un sistema può usare più database perché i suoi carichi di lavoro differiscono:

- MySQL/PostgreSQL per ordini e pagamenti che richiedono integrità relazionale;
- MongoDB per contenuti di prodotti flessibili o profili cliente;
- Redis per sessioni di breve durata e voci di cache;
- Neo4j per raccomandazioni o percorsi di frode;
- Cassandra per storico di eventi ad alto volume.

Questo non è gratuito: ogni DBMS aggiuntivo aggiunge deployment, monitoraggio, backup, sicurezza, sincronizzazione e complessità per gli sviluppatori. La persistenza poliglotta è giustificata solo quando il beneficio sul carico di lavoro supera quel costo operativo.

### Posizione orale finale

Il NoSQL non è un sostituto di SQL. È un insieme di modelli di dati alternativi che ottimizzano intenzionalmente strutture e carichi distribuiti diversi. La risposta rigorosa è: scegliere database relazionali quando integrità, transazioni, join e query ad-hoc dominano; scegliere una famiglia NoSQL quando il suo modello specifico corrisponde all'aggregato, al lookup per chiave, alla serie temporale partizionata o all'attraversamento del grafo che domina.

**Risposta orale:**

> "La scelta tra SQL e NoSQL deve partire dai requisiti. Scelgo un database relazionale quando sono centrali transazioni ACID, vincoli di integrità, join e report non previsti. Scelgo un modello NoSQL quando il carico dominante è, per esempio, la lettura di documenti aggregati, l'accesso diretto per chiave, una serie temporale distribuita o l'attraversamento di un grafo. In un'architettura poliglotta si possono usare più tecnologie, ma ogni DBMS aggiunge complessità operativa."

---

## Priorità di studio

### Must know

- **Significato e motivazione del NoSQL:** "Not Only SQL", modelli di dati alternativi, struttura flessibile, distribuzione orizzontale e compromessi specifici per carico di lavoro.

  **Risposta orale:**
  > "NoSQL significa comunemente Not Only SQL. Non indica un unico modello, ma una famiglia di basi di dati non relazionali, nate per esigenze come scalabilità orizzontale, schemi flessibili e sistemi distribuiti. Non sono migliori in assoluto: ottimizzano casi d'uso specifici."

- **Database documentale e MongoDB:** BSON, aggregati annidati, schema flessibile, CRUD, aggregazione, ed embedding vs riferimenti.

  **Risposta orale:**
  > "MongoDB è un database documentale: memorizza documenti BSON con campi, oggetti annidati e array. Conviene incorporare dati che appartengono allo stesso aggregato e vengono letti insieme; conviene usare riferimenti quando i dati sono condivisi, indipendenti o crescono senza limite."

- **Database key-value e Redis:** accesso per chiave esatta, TTL, cache, sessioni, hash e contatori.

  **Risposta orale:**
  > "Un database key-value associa una chiave univoca a un valore. Redis mantiene strutture dati in memoria ed è adatto a cache, sessioni e contatori, perché offre accesso molto rapido per chiave e scadenza tramite TTL. Non è pensato per join o interrogazioni relazionali complesse."

- **Database wide-column e Cassandra:** partition key, clustering key, tabelle guidate dalle query e carichi di scritture pesanti/serie temporali.

  **Risposta orale:**
  > "Cassandra è un database wide-column distribuito. La partition key decide dove sono memorizzati i dati, mentre le clustering key ordinano le righe nella partizione. Lo schema viene progettato in base alle query ed è adatto a grandi volumi di scritture, log, IoT e serie temporali."

- **Database a grafo e Neo4j:** nodi, relazioni tipizzate, proprietà e attraversamento di percorsi.

  **Risposta orale:**
  > "Un database a grafo rappresenta nodi, relazioni tipizzate e proprietà. Neo4j usa Cypher per descrivere pattern e percorsi. È particolarmente adatto quando le connessioni sono il centro delle query, per esempio social network, raccomandazioni e rilevamento delle frodi."

- **Scelta SQL vs NoSQL e precisione sul CAP.**

  **Risposta orale:**
  > "La scelta dipende dal carico e dai vincoli. Il relazionale è preferibile per transazioni ACID, vincoli forti, join e report ad hoc. Un modello NoSQL è preferibile quando conta soprattutto un accesso specifico, la distribuzione orizzontale o la flessibilità dei dati. Nel teorema CAP, durante una partizione di rete bisogna scegliere tra coerenza e disponibilità per le operazioni coinvolte."

### Should know

- Denormalizzazione: perché velocizza un percorso di accesso selezionato e perché complica gli aggiornamenti.
- Indici MongoDB, validazione, atomicità sul singolo documento e fasi di aggregazione.
- Consistenza eventuale vs consistenza forte/regolabile; perché NoSQL non implica un unico modello di consistenza fisso.
- Persistenza poliglotta e il suo costo operativo.

### Only if asked

- Internals di sharding/replica set MongoDB, modalità di persistenza Redis, livelli di consistenza e compaction Cassandra, internals di storage Neo4j, o dimostrazioni formali del CAP.
- Confronti dettagliati distributed-SQL/NewSQL.

---

## Fonti

- `materials/informatica/SQL_NoSQL_Evoluzione_Architetturale.pdf`
- Conoscenza standard su MongoDB, Redis, Apache Cassandra/CQL, Neo4j/Cypher, sistemi distribuiti e NoSQL per le integrazioni pratiche e di precisione esplicitamente indicate.
