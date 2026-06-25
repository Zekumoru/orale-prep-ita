# Simulazione Maturità 2024 — A038 Sistemi e Reti — Soluzione completa

## Analisi dello scenario

La traccia descrive un'infrastruttura regionale in fibra ottica che connette:
- Enti locali
- Scuole
- Strutture sanitarie pubbliche
- Un data-center regionale (fascicolo sanitario elettronico)

**Nuovo requisito:** estendere la rete per connettere ~2000 strutture sanitarie private convenzionate, con possibili incrementi futuri. Ogni struttura deve poter inviare dati sanitari al data-center regionale.

**Vincoli chiave:**
- Rete complessiva: 10.0.0.0/8
- Sottorete per strutture private: 10.100.0.0/16
- Minimo 8 indirizzi IP per struttura
- Ciascuna struttura NON deve poter accedere alle reti delle altre
- La connessione NON fornisce accesso generalizzato a Internet
- La società regionale fornisce un dispositivo di connessione configurato e gestito da remoto
- Dati sanitari = dati sensibili → massima attenzione alla sicurezza

---

## PRIMA PARTE

### Punto 1 — Infrastruttura di rete e piano di indirizzamento

#### Infrastruttura pre-esistente

La rete regionale in fibra ottica è organizzata secondo una topologia gerarchica a stella:

```
                        ┌─────────────────────┐
                        │   DATA-CENTER        │
                        │   REGIONALE          │
                        │   (fascicolo         │
                        │    sanitario         │
                        │    elettronico)      │
                        └─────────┬───────────┘
                                  │
                        ┌─────────┴───────────┐
                        │  CORE ROUTER/SWITCH  │
                        │  REGIONALE           │
                        │  (backbone in fibra) │
                        └──┬──────┬──────┬────┘
                           │      │      │
              ┌────────────┘      │      └────────────┐
              │                   │                    │
    ┌─────────┴──────┐  ┌────────┴───────┐  ┌────────┴───────┐
    │ NODO PROVINCIALE│  │NODO PROVINCIALE│  │NODO PROVINCIALE│
    │ (Router/Switch) │  │(Router/Switch) │  │(Router/Switch) │
    └──┬─────┬───┬───┘  └───┬────┬───┬───┘  └───────────────┘
       │     │   │           │    │   │
       │     │   │           │    │   │
    Enti  Scuole Strutt.  Enti Scuole Strutt.
    locali       sanitarie locali      sanitarie
                 pubbliche             pubbliche
```

La rete backbone in fibra ottica collega il data-center regionale ai nodi provinciali (o di area) tramite router/switch di livello 3. Da ciascun nodo provinciale partono le connessioni in fibra verso le singole strutture (enti locali, scuole, strutture sanitarie pubbliche).

#### Piano di indirizzamento pre-esistente (rete 10.0.0.0/8)

| Tipologia | Sottorete assegnata | Note |
|---|---|---|
| Backbone / interconnessione nodi | 10.0.0.0/16 | Indirizzi per i collegamenti punto-punto tra i nodi |
| Enti locali | 10.1.0.0/16 | Sottoreti assegnate ai singoli enti |
| Scuole | 10.2.0.0/16 | Sottoreti assegnate alle singole scuole |
| Strutture sanitarie pubbliche | 10.3.0.0/16 | Sottoreti assegnate alle strutture pubbliche |
| Data-center regionale | 10.50.0.0/16 | Server, storage, servizi centrali |
| **Strutture sanitarie private (NUOVO)** | **10.100.0.0/16** | **Come da traccia** |

#### Piano di indirizzamento per le strutture sanitarie private (10.100.0.0/16)

**Calcolo del subnetting:**

- Strutture da connettere: ~2000 (con possibili incrementi futuri)
- Minimo 8 indirizzi complessivi per struttura
- Sottorete disponibile: 10.100.0.0/16 = 65.536 indirizzi

**Scelta della maschera: /28 (16 indirizzi per sottorete, 14 utilizzabili)**

Perché non /29 (8 indirizzi esatti)?
- /29 darebbe esattamente 8 indirizzi (6 utilizzabili), rispettando il minimo, ma senza margine
- /28 fornisce 16 indirizzi (14 utilizzabili), offrendo margine per la crescita interna di ciascuna struttura
- Con /28: 65.536 / 16 = **4.096 sottoreti disponibili**, ampiamente superiore alle 2.000 necessarie, con margine per incrementi futuri

**Esempi di assegnazione:**

| Struttura | Sottorete | Maschera | Indirizzo di rete | Primo utilizzabile | Ultimo utilizzabile | Broadcast |
|---|---|---|---|---|---|---|
| Struttura privata 1 | 10.100.0.0/28 | 255.255.255.240 | 10.100.0.0 | 10.100.0.1 | 10.100.0.14 | 10.100.0.15 |
| Struttura privata 2 | 10.100.0.16/28 | 255.255.255.240 | 10.100.0.16 | 10.100.0.17 | 10.100.0.30 | 10.100.0.31 |
| Struttura privata 3 | 10.100.0.32/28 | 255.255.255.240 | 10.100.0.32 | 10.100.0.33 | 10.100.0.46 | 10.100.0.47 |
| ... | ... | ... | ... | ... | ... | ... |
| Struttura privata 2000 | 10.100.124.192/28 | 255.255.255.240 | 10.100.124.192 | 10.100.124.193 | 10.100.124.206 | 10.100.124.207 |

**Nota:** il salto tra le sottoreti è di 16 (256 - 240 = 16), poiché la maschera /28 corrisponde a 255.255.255.240.

#### Evoluzione dell'infrastruttura per il nuovo servizio

```
                        ┌─────────────────────┐
                        │   DATA-CENTER        │
                        │   REGIONALE          │
                        │ ┌─────────────────┐  │
                        │ │ Server fascicolo │  │
                        │ │ sanitario        │  │
                        │ │ elettronico      │  │
                        │ ├─────────────────┤  │
                        │ │ Firewall interno │  │
                        │ └─────────────────┘  │
                        └─────────┬───────────┘
                                  │
                        ┌─────────┴───────────┐
                        │  CORE ROUTER/SWITCH  │
                        │  REGIONALE           │
                        └──┬──────┬──────┬────┘
                           │      │      │
              ┌────────────┘      │      └─────────────────┐
              │                   │                         │
    ┌─────────┴──────┐  ┌────────┴───────┐       ┌────────┴───────────┐
    │ NODO PROVINCIA 1│  │NODO PROVINCIA 2│       │ NODO PROVINCIA N   │
    │ (Router/Switch) │  │(Router/Switch) │       │ (Router/Switch)    │
    └──┬─────┬───┬───┘  └───┬────┬───┬───┘       └──┬─────┬──────┬───┘
       │     │   │           │    │   │               │     │      │
    Enti  Scuole Strutt.  Enti Scuole Strutt.    Strutt. Strutt. Strutt.
    locali       san.pub  locali      san.pub    priv.1  priv.2  priv.3
                                                  /28     /28     /28
```

Le strutture sanitarie private convenzionate vengono connesse ai nodi provinciali esistenti tramite nuove tratte in fibra ottica. Ciascuna struttura riceve un router/firewall fornito dalla società regionale, che la connette alla rete regionale con la propria sottorete /28 dedicata.

---

### Punto 2 — Dispositivo fornito alle strutture private

#### Tipologia

Si fornisce un **router/firewall managed** (ad esempio Cisco ISR o equivalente), configurato e gestito da remoto dalla società regionale.

#### Caratteristiche hardware

| Porta | Tipo | Collegamento | Indirizzo IP |
|---|---|---|---|
| GigabitEthernet 0/0 (WAN) | Porta SFP fibra ottica | Collegamento verso la rete regionale in fibra | Es. 10.100.0.1/28 (primo indirizzo della sottorete assegnata) |
| GigabitEthernet 0/1 (LAN) | Porta RJ-45 Ethernet 1 Gbps | Collegamento verso la LAN interna della struttura privata | Es. 192.168.1.1/24 (gateway della rete interna) |
| Console | Porta console RJ-45/USB | Configurazione locale di emergenza | — |

#### Configurazione di rete

- **Porta WAN (G0/0):** indirizzo IP statico dalla sottorete /28 assegnata (es. 10.100.0.1/28), gateway verso il nodo provinciale
- **Porta LAN (G0/1):** indirizzo IP statico nella rete interna della struttura (es. 192.168.1.1/24), funge da gateway per la LAN della struttura

#### Servizi configurati sul dispositivo

1. **Routing statico:** rotta predefinita verso il nodo provinciale per raggiungere il data-center regionale. Nessuna rotta verso Internet o altre sottoreti.

2. **ACL (Access Control List):** regole che consentono il traffico esclusivamente tra la sottorete della struttura e il data-center regionale (10.50.0.0/16). Tutto il traffico verso altre sottoreti (altre strutture, Internet) è bloccato.

   Esempio ACL:
   ```
   access-list 100 permit ip 10.100.0.0 0.0.0.15 10.50.0.0 0.0.255.255
   access-list 100 deny ip 10.100.0.0 0.0.0.15 any
   ```
   Questo consente il traffico dalla sottorete della struttura (10.100.0.0/28, wildcard 0.0.0.15) verso il data-center (10.50.0.0/16) e blocca tutto il resto.

3. **VPN IPsec (tunnel site-to-site):** tunnel cifrato tra il router della struttura e il firewall del data-center, per proteggere i dati sanitari in transito sulla rete regionale.

4. **NAT (Network Address Translation):** traduzione degli indirizzi della LAN interna (192.168.x.x) verso gli indirizzi della sottorete /28 assegnata, per consentire ai dispositivi interni di comunicare con il data-center.

5. **Gestione remota (SSH):** accesso SSH abilitato esclusivamente dalla sottorete di gestione della società regionale, per la configurazione e il monitoraggio da remoto.

6. **SNMP:** per il monitoraggio centralizzato dello stato del dispositivo e della connessione da parte della società regionale.

7. **NTP (Network Time Protocol):** sincronizzazione dell'orologio del dispositivo con un server NTP del data-center, necessaria per la coerenza dei log e per il corretto funzionamento di IPsec.

---

### Punto 3 — Connessione della LAN pre-esistente alla rete regionale

Ipotizziamo che una struttura sanitaria privata convenzionata disponga già di una LAN interna così composta:
- Un router/firewall per l'accesso a Internet
- Uno switch L2 per la rete locale
- PC, stampanti, dispositivi medicali collegati via Ethernet
- Eventuale access point Wi-Fi
- Un server locale per la gestione dei dati clinici
- Indirizzamento privato: 192.168.1.0/24

#### Intervento necessario

Il nuovo dispositivo regionale (router/firewall) viene collegato alla LAN esistente tramite la porta LAN (G0/1) allo switch della struttura. La rete della struttura mantiene il suo indirizzamento e la sua infrastruttura invariati.

```
Internet ← Router/FW esistente → Switch L2 ← PC, server, stampanti
                                     │
                   Router regionale ─┘
                   (G0/1 → 192.168.1.1 o .2)
                   (G0/0 → 10.100.0.x/28 → fibra regionale)
                        │
                   Rete regionale in fibra → Data-center
```

#### Configurazioni necessarie

1. **Sul router regionale:** la porta LAN viene configurata con un indirizzo IP compatibile con la rete interna della struttura (es. 192.168.1.2/24). Il NAT traduce gli indirizzi della rete interna verso la sottorete /28 assegnata.

2. **Sui dispositivi della struttura (PC, server):** si aggiunge una rotta statica per raggiungere la rete del data-center regionale (10.50.0.0/16) attraverso il router regionale (192.168.1.2), oppure si configura il server locale per utilizzare il router regionale come gateway per la destinazione specifica.

3. **Sullo switch L2:** non sono necessarie modifiche, basta collegare la porta LAN del router regionale a una porta libera dello switch.

4. **Sul router/firewall esistente della struttura:** non sono necessarie modifiche significative. Il traffico verso Internet continua a passare dal router esistente. Solo il traffico verso il data-center regionale viene instradato attraverso il router regionale.

#### Apparati aggiuntivi

Non sono necessari apparati aggiuntivi oltre al router regionale fornito dalla società. L'unico requisito è un cavo Ethernet per collegare la porta LAN del router regionale allo switch esistente, e il collegamento in fibra ottica dalla presa di rete regionale alla porta WAN del router.

Se la struttura non dispone di una terminazione in fibra ottica, sarà necessaria l'installazione di:
- **ONT/ONU (Optical Network Terminal):** dispositivo che converte il segnale ottico in segnale elettrico, a meno che il router regionale non disponga già di una porta SFP per fibra.

---

### Punto 4 — Sicurezza dei dati sanitari

#### Natura dei dati

I dati trattati sono dati sanitari dei cittadini, classificati come **dati particolari (ex dati sensibili)** ai sensi del GDPR (Regolamento UE 2016/679) e del Codice in materia di protezione dei dati personali. Richiedono misure di sicurezza rafforzate.

#### Misure di sicurezza per il trasferimento dei dati

1. **Cifratura in transito (VPN IPsec):** tutto il traffico tra la struttura sanitaria e il data-center viaggia all'interno di un tunnel VPN IPsec site-to-site, che garantisce:
   - **Confidenzialità:** cifratura AES-256 dei dati
   - **Integrità:** verifica che i dati non siano stati modificati in transito (SHA-256)
   - **Autenticazione:** certificati digitali per verificare l'identità di entrambi gli endpoint

2. **Protocollo di trasferimento:** i dati vengono trasferiti tramite protocollo **SFTP (SSH File Transfer Protocol)** o **HTTPS** all'interno del tunnel VPN, aggiungendo un ulteriore livello di cifratura a livello applicativo.

3. **Autenticazione del dispositivo:** il router regionale si autentica al data-center tramite **certificati digitali X.509**, garantendo che solo dispositivi autorizzati possano stabilire connessioni.

4. **ACL sul firewall del data-center:** il firewall del data-center accetta connessioni esclusivamente dalle sottoreti delle strutture convenzionate (10.100.0.0/16), bloccando qualsiasi accesso non autorizzato.

#### Misure di sicurezza per l'archiviazione dei dati

1. **Cifratura a riposo:** i dati archiviati nel data-center sono cifrati con algoritmo **AES-256**, in modo che anche in caso di accesso fisico non autorizzato ai dischi, i dati risultino illeggibili.

2. **Controllo degli accessi:** accesso ai dati basato sul **principio del minimo privilegio**. Solo il personale autorizzato può accedere ai dati, con autenticazione tramite credenziali personali e MFA.

3. **Logging e auditing:** tutte le operazioni di accesso e modifica ai dati vengono registrate in log inalterabili, per garantire la tracciabilità e il rispetto della normativa.

4. **Storage ridondante:** i dati sono archiviati su sistemi **SAN con dischi in RAID 6** (tolleranza al guasto di 2 dischi), garantendo la disponibilità e l'integrità dei dati.

5. **Backup:** backup completo settimanale e incrementale giornaliero, con copia su un sito secondario geograficamente separato per il disaster recovery.

#### Modalità e schedulazione del trasferimento dati

Il trasferimento dei dati dalle strutture sanitarie al data-center avviene secondo due modalità:

1. **Trasferimento programmato (batch notturno):**
   - Ogni notte (es. alle 02:00), il server locale della struttura trasferisce automaticamente al data-center tutti i dati delle prestazioni sanitarie effettuate durante la giornata
   - Il trasferimento avviene tramite SFTP su tunnel VPN IPsec
   - Al termine del trasferimento, il data-center invia un **acknowledgment (conferma di ricezione)** alla struttura, verificando l'integrità dei dati tramite **checksum SHA-256**
   - In caso di mancata conferma, il trasferimento viene ripetuto automaticamente

2. **Trasferimento in tempo reale (per dati urgenti):**
   - Per prestazioni urgenti o critiche, il sistema consente il trasferimento immediato dei dati tramite **HTTPS (API REST)** verso il data-center
   - Questo garantisce che i dati siano immediatamente disponibili nel fascicolo sanitario elettronico per altri medici

La schedulazione temporale prevede che i trasferimenti batch notturni avvengano in fasce orarie a basso carico di rete (02:00–06:00), distribuendo i trasferimenti delle diverse strutture in slot temporali differenti per evitare congestione sulla rete regionale.

---

## SECONDA PARTE

### Quesito I — Strategie per malfunzionamenti della connessione e dei sistemi di archiviazione

#### Malfunzionamenti della connessione durante il trasferimento dati

1. **Meccanismo di retry automatico:** in caso di interruzione della connessione durante il trasferimento, il sistema rileva il fallimento (assenza di acknowledgment) e ripete automaticamente il trasferimento dopo un intervallo predefinito (es. 15 minuti). Il numero massimo di tentativi è configurabile (es. 5 tentativi).

2. **Trasferimento incrementale e ripresa (resume):** il protocollo di trasferimento supporta la ripresa dal punto di interruzione. Se un file di grandi dimensioni (es. immagini diagnostiche) viene interrotto, il trasferimento riprende dal punto in cui si era fermato, senza dover reinviare l'intero file.

3. **Buffer locale:** i dati da trasferire vengono mantenuti in un **buffer locale** sul server della struttura fino alla conferma di avvenuta ricezione da parte del data-center. I dati vengono rimossi dal buffer solo dopo la ricezione dell'acknowledgment con verifica del checksum.

4. **Connessione di backup:** in caso di guasto prolungato della connessione in fibra, la struttura può utilizzare una connessione Internet di backup (es. collegamento xDSL/4G esistente) per stabilire una VPN client-to-site temporanea verso il data-center e completare il trasferimento.

5. **Monitoraggio e alerting:** il sistema di monitoraggio centralizzato della società regionale (basato su protocollo SNMP) rileva in tempo reale lo stato delle connessioni di tutte le strutture. In caso di guasto, viene generato automaticamente un alert al team di assistenza tecnica.

#### Malfunzionamenti dei sistemi di archiviazione

1. **RAID 6 sui sistemi di storage del data-center:** la configurazione RAID 6 tollera il guasto contemporaneo di 2 dischi, garantendo la continuità del servizio anche durante le operazioni di sostituzione.

2. **Replica sincrona:** i dati vengono replicati in tempo reale su un secondo sistema di storage all'interno del data-center (mirroring), garantendo la disponibilità immediata in caso di guasto del sistema primario.

3. **Backup multi-livello:**
   - Backup completo settimanale
   - Backup incrementale giornaliero
   - Backup su sito secondario geograficamente separato (disaster recovery)
   - **RPO: 24 ore** (perdita massima: i dati dell'ultimo giorno)
   - **RTO: 4 ore** (ripristino operativo entro 4 ore)

4. **UPS e generatore:** i sistemi di archiviazione del data-center sono protetti da gruppi di continuità (UPS) e generatori diesel per garantire l'alimentazione elettrica continua.

5. **Storage locale come fallback:** ciascuna struttura sanitaria mantiene una copia locale dei dati trasferiti per un periodo di almeno 30 giorni. In caso di perdita dei dati nel data-center, è possibile richiedere il re-invio dai server locali delle strutture.

---

### Quesito II — Autenticazione a più fattori per il fascicolo sanitario elettronico

#### Contesto

Il cittadino deve poter accedere via web al proprio fascicolo sanitario elettronico per consultare accertamenti diagnostici e visite specialistiche. Trattandosi di dati sanitari sensibili, l'accesso richiede un'autenticazione qualificata a più fattori (MFA).

#### Forme di autenticazione qualificata

1. **SPID (Sistema Pubblico di Identità Digitale) di livello 2:**
   - **Primo fattore (qualcosa che l'utente conosce):** username e password SPID
   - **Secondo fattore (qualcosa che l'utente possiede):** codice OTP (One-Time Password) generato dall'app dell'Identity Provider sullo smartphone del cittadino, oppure inviato via SMS
   - SPID livello 2 è lo standard richiesto per l'accesso ai servizi sanitari pubblici in Italia

2. **CIE (Carta d'Identità Elettronica):**
   - **Primo fattore (qualcosa che l'utente possiede):** la carta d'identità elettronica con chip NFC
   - **Secondo fattore (qualcosa che l'utente conosce):** il PIN personale della CIE
   - Il cittadino avvicina la CIE allo smartphone con NFC, inserisce il PIN e viene autenticato
   - L'autenticazione avviene tramite il certificato digitale contenuto nel chip della CIE

3. **CNS (Carta Nazionale dei Servizi) / Tessera Sanitaria con chip:**
   - **Primo fattore (qualcosa che l'utente possiede):** la tessera sanitaria con microchip
   - **Secondo fattore (qualcosa che l'utente conosce):** il PIN
   - Richiede un lettore di smart card collegato al computer
   - Il certificato digitale sulla CNS garantisce l'identità del cittadino

#### Architettura tecnica dell'accesso

```
Cittadino (browser) → HTTPS → Portale web fascicolo sanitario
                                    │
                              Autenticazione SPID/CIE/CNS
                                    │
                              Identity Provider (verifica MFA)
                                    │
                              Token di sessione (es. JWT)
                                    │
                              Application server → Database fascicolo sanitario
```

1. Il cittadino accede al portale web tramite **HTTPS** (TLS con certificato)
2. Seleziona il metodo di autenticazione (SPID, CIE, o CNS)
3. Viene reindirizzato all'Identity Provider per l'autenticazione MFA
4. Dopo l'autenticazione, riceve un token di sessione sicuro
5. Il portale mostra esclusivamente i dati del fascicolo sanitario del cittadino autenticato (principio del minimo privilegio)

#### Misure di sicurezza aggiuntive

- **HTTPS obbligatorio** con certificato TLS per tutta la comunicazione
- **Timeout di sessione:** la sessione scade dopo 15 minuti di inattività
- **Logging:** ogni accesso viene registrato con data, ora, identità del cittadino e dati consultati
- **Limitazione dei tentativi:** dopo 5 tentativi di autenticazione falliti, l'account viene temporaneamente bloccato

---

## Cosa osservare in questa traccia (note di studio)

### Differenze rispetto alle tracce "aziendali classiche"

Questa traccia NON è il classico scenario "azienda con DMZ, Active Directory, VPN per dipendenti remoti." È uno scenario di **infrastruttura pubblica regionale** con focus su:

1. **Subnetting reale con vincoli precisi** — 10.100.0.0/16, ~2000 strutture, minimo 8 IP ciascuna. Devi saper calcolare la maschera giusta (/28) e giustificare la scelta.

2. **Isolamento tra sottoreti** — ogni struttura non deve vedere le altre. Questo si risolve con ACL sui router e routing controllato, non con VLAN (siamo su rete WAN, non LAN).

3. **Dispositivo di confine** — la traccia chiede specificamente un dispositivo con porte, configurazione, servizi. Devi descrivere un router con porte specifiche (SFP fibra + RJ-45 Ethernet), non un generico "si usa un router."

4. **Integrazione con LAN esistente** — come collegare una nuova rete a un'infrastruttura già in funzione senza modificarla troppo. Il concetto chiave è il routing selettivo.

5. **Sicurezza dei dati sanitari** — GDPR, cifratura in transito (VPN/IPsec, SFTP) e a riposo (AES-256), certificati digitali, logging. La traccia chiede anche la schedulazione temporale dei trasferimenti.

### Tecnologie chiave usate in questa soluzione

| Tecnologia | Dove è stata usata | Perché |
|---|---|---|
| Subnetting /28 | Piano di indirizzamento | 2000+ strutture con 8+ IP ciascuna dentro 10.100.0.0/16 |
| ACL | Router di ciascuna struttura | Isolamento: ogni struttura comunica solo con il data-center |
| VPN IPsec site-to-site | Tra ogni struttura e il data-center | Cifratura dati sanitari in transito |
| SFTP / HTTPS | Trasferimento dati | Protocolli sicuri per il trasferimento file |
| NAT | Router regionale | Traduzione indirizzi LAN privati → sottorete /28 |
| RAID 6 | Storage data-center | Tolleranza guasto 2 dischi per dati critici |
| Certificati X.509 | Autenticazione dispositivi | Solo router autorizzati possono connettersi |
| AES-256 | Cifratura a riposo | Dati sanitari cifrati sui dischi del data-center |
| SPID / CIE / CNS | Autenticazione cittadini | MFA per accesso al fascicolo sanitario |
| SNMP | Monitoraggio | Stato connessioni e dispositivi in tempo reale |
| Checksum SHA-256 | Verifica trasferimenti | Integrità dei dati trasferiti |

### Pattern riutilizzabili per domani

Anche se la traccia di domani sarà diversa, da questa soluzione puoi riutilizzare:

1. **Il metodo di calcolo subnetting:** identifica vincoli (quante sottoreti? quanti host?) → scegli la maschera → calcola il salto → mostra esempi
2. **La struttura ACL:** specifica cosa è permesso e cosa è negato, con indirizzi e wildcard mask
3. **La coppia VPN IPsec + SFTP/HTTPS** per dati sensibili in transito
4. **La coppia AES-256 + RAID + backup** per dati sensibili a riposo
5. **Il concetto di trasferimento batch + acknowledgment + retry** per la schedulazione
6. **SPID/CIE come autenticazione MFA** per servizi pubblici italiani (molto specifico ma realistico)
7. **RPO/RTO** nella sezione tolleranza ai guasti
