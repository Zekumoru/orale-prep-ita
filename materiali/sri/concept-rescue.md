# Concept Rescue — Explanations from the session

## 802.1Q / Trunk / Router-on-a-stick

### 1. Explanation in English
802.1Q is the IEEE standard for VLAN tagging. On trunk links (switch-to-switch or switch-to-router), frames carry a 4-byte tag with the VLAN ID so the receiving device knows which VLAN they belong to. Access ports (to end devices) belong to one VLAN and don't tag. Router-on-a-stick uses 802.1Q on a single router interface split into sub-interfaces, one per VLAN, each with its own subnet.

### 2. Definizione in italiano
Lo standard IEEE 802.1Q consente il trasporto di traffico appartenente a più VLAN su un unico collegamento fisico (trunk). Ogni frame Ethernet viene contrassegnato con un tag che identifica la VLAN di appartenenza, permettendo ai dispositivi di rete di instradare correttamente il traffico.

### 3. Quando citarlo nella prova
When describing inter-VLAN communication, switch-to-switch links, or router-on-a-stick configurations.

### 4. Frase/paragrafo pronto per la prova
Le porte trunk tra gli switch utilizzano lo standard IEEE 802.1Q per il trasporto del traffico di più VLAN su un unico collegamento fisico. Ogni frame viene contrassegnato con un tag identificativo della VLAN, consentendo agli switch e ai router di gestire correttamente la separazione del traffico.

### 5. Errori da evitare
- Don't say 802.1Q is only for router-on-a-stick — it's for any trunk link
- Don't confuse access port (one VLAN, no tag) with trunk port (multiple VLANs, tagged)
- Remember native VLAN = the untagged VLAN on a trunk (default VLAN 1)

---

## VLAN ↔ Subnet relationship

### 1. Explanation in English
Each VLAN gets its own subnet. VLAN separates at L2 (switch), subnet addresses at L3 (IP). Inter-VLAN routing requires a L3 switch or router-on-a-stick. ACLs are applied at the routing point to control which VLANs can communicate.

### 2. Definizione in italiano
Ogni VLAN viene associata a una propria sottorete IP. La VLAN opera a livello 2 (separazione logica del traffico), mentre la sottorete opera a livello 3 (indirizzamento IP). Per consentire la comunicazione tra VLAN diverse è necessario un dispositivo di livello 3 (switch L3 o router), sul quale si applicano le ACL per controllare il traffico.

### 3. Quando citarlo nella prova
Any scenario with departments, separation of traffic, or IP addressing plan.

### 4. Frase/paragrafo pronto per la prova
La rete locale viene segmentata in VLAN distinte per ciascun reparto o servizio. Ad ogni VLAN viene assegnata una sottorete IP dedicata (ad esempio, VLAN 10 — Amministrazione — 192.168.10.0/24, VLAN 20 — Produzione — 192.168.20.0/24). La comunicazione tra le VLAN è gestita da uno switch di livello 3, sul quale vengono configurate ACL per consentire o bloccare il traffico in base alle esigenze di sicurezza.

### 5. Errori da evitare
- Never mention VLANs without also specifying the associated subnets
- Don't say VLANs are only for efficiency — they are also for security (segmentation)
- Don't forget that inter-VLAN routing needs a L3 device

---

## Active Directory

### 1. Explanation in English
Active Directory (AD) is a Microsoft directory service on Windows Server. It provides centralized identity management (users, groups, computers) via a Domain Controller, Single Sign-On (SSO), and Group Policy (GPO) for enforcing rules across all domain machines. Protocols: LDAP (query/manage directory), Kerberos (authentication/SSO), DNS (locating domain controllers — AD won't work without it).

### 2. Definizione in italiano
Active Directory è un servizio di directory di Microsoft che consente la gestione centralizzata di utenti, gruppi e risorse di rete all'interno di un dominio. Utilizza il protocollo LDAP per le interrogazioni alla directory, Kerberos per l'autenticazione sicura e il Single Sign-On, e DNS per la localizzazione dei servizi di dominio.

### 3. Quando citarlo nella prova
Any scenario with a company, multiple users/departments, or need for centralized management and authentication. Almost every exam scenario.

### 4. Frase/paragrafo pronto per la prova
Per la gestione centralizzata degli utenti e delle risorse di rete si adotta Windows Server con il servizio Active Directory. Tramite il protocollo LDAP si gestiscono utenti, gruppi e unità organizzative, mentre il protocollo Kerberos garantisce l'autenticazione sicura e il Single Sign-On. Le Group Policy (GPO) consentono di applicare criteri di sicurezza uniformi su tutti i dispositivi del dominio.

### 5. Errori da evitare
- Don't just say "Active Directory for authentication" — mention LDAP, Kerberos, and DNS
- Don't forget GPO (Group Policy) — it's a key advantage of AD
- Don't confuse LDAP (directory queries) with Kerberos (authentication)

---

## SSO / Kerberos (deeper clarification)

### 1. Explanation in English
SSO (Single Sign-On) = log in once, access all authorized resources without re-entering credentials. Kerberos is the protocol that implements SSO inside Active Directory. It works by issuing time-limited tickets — passwords never travel across the network. You authenticate once, get a ticket, then show the ticket to each service you access.

The chain: User logs in → PC asks **DNS** for the **Domain Controller** IP → DC runs **Kerberos** to authenticate → user gets a ticket → SSO works for all domain resources.

### 2. Definizione in italiano
Il Single Sign-On (SSO) consente all'utente di autenticarsi una sola volta per accedere a tutte le risorse autorizzate del dominio. Il protocollo Kerberos implementa il SSO all'interno di Active Directory rilasciando ticket temporanei, evitando la trasmissione delle credenziali sulla rete.

### 3. Quando citarlo nella prova
Whenever you mention Active Directory or authentication in a company with multiple services/resources.

### 4. Frase/paragrafo pronto per la prova
L'autenticazione degli utenti avviene tramite il protocollo Kerberos, integrato in Active Directory, che consente il Single Sign-On: l'utente si autentica una sola volta presso il Domain Controller e riceve un ticket temporaneo, utilizzabile per accedere a tutte le risorse del dominio senza dover reinserire le credenziali. Questo approccio migliora sia la sicurezza, poiché le password non vengono trasmesse in rete, sia l'usabilità per gli utenti.

### 5. Errori da evitare
- Don't describe the full TGT/KDC ticket exchange — just say "ticket-based, no passwords on the network"
- Don't forget that Kerberos depends on DNS to find the Domain Controller
- Don't confuse SSO with "saving passwords in a browser" — SSO is server-side, protocol-level

---

## DNS (clarification: protocol vs server)

### 1. Explanation in English
DNS is both a protocol and a service. The DNS protocol defines how domain names are resolved to IP addresses. A DNS server is the machine running this service. In the context of Active Directory, DNS is critical because domain-joined computers use it to locate the Domain Controller. No DNS = no AD login.

### 2. Definizione in italiano
Il DNS (Domain Name System) è sia un protocollo che un servizio di rete. Come protocollo, definisce il meccanismo di risoluzione dei nomi di dominio in indirizzi IP. Come servizio, viene eseguito su un server dedicato che risponde alle richieste di risoluzione. In un dominio Active Directory, il DNS è indispensabile per la localizzazione dei Domain Controller.

### 3. Quando citarlo nella prova
Always. Every company network needs DNS. Mention it in the software/services section and when discussing Active Directory.

### 4. Frase/paragrafo pronto per la prova
Il servizio DNS viene configurato per la risoluzione dei nomi di dominio interni ed esterni. In un ambiente Active Directory, il DNS è indispensabile in quanto consente ai client di localizzare i Domain Controller per l'autenticazione. Si prevede un server DNS primario e uno secondario per garantire la continuità del servizio.

### 5. Errori da evitare
- Don't say DNS is "just for websites" — in a company network, it's critical infrastructure for AD
- Always mention redundancy: primary + secondary DNS server
- Don't forget: DNS server is typically listed in both hardware AND software sections of your answer

---

## Domain Controller

### 1. Explanation in English
A Domain Controller (DC) is a Windows Server with Active Directory installed. It stores all user accounts, handles Kerberos authentication, distributes Group Policies, and answers LDAP queries. Companies should have at least two DCs for redundancy.

### 2. Definizione in italiano
Il Domain Controller è un server Windows su cui è installato il servizio Active Directory. Gestisce l'autenticazione degli utenti, archivia gli account e i gruppi, e distribuisce le Group Policy ai dispositivi del dominio.

### 3. Quando citarlo nella prova
When listing hardware/servers in a company network that uses Active Directory.

### 4. Frase/paragrafo pronto per la prova
Si prevedono almeno due Domain Controller con Windows Server per garantire la ridondanza del servizio di autenticazione. I Domain Controller gestiscono il database degli utenti e dei gruppi tramite Active Directory e distribuiscono le policy di sicurezza (GPO) a tutti i dispositivi del dominio.

### 5. Errori da evitare
- Always say "at least two" for redundancy — a single DC is a single point of failure
- Don't forget: the DC is a Windows Server, not a separate appliance

---

## RAID (1, 5, 6)

### 1. Explanation in English
RAID provides disk-level fault tolerance. RAID 1 = mirroring (2 disks, same data). RAID 5 = data + parity distributed across 3+ disks, tolerates 1 disk failure. RAID 6 = like RAID 5 but tolerates 2 failures (4+ disks).

### 2. Definizione in italiano
Il RAID (Redundant Array of Independent Disks) è una tecnologia che combina più dischi per garantire la tolleranza ai guasti. RAID 1 utilizza il mirroring, RAID 5 distribuisce dati e parità su almeno tre dischi, consentendo il funzionamento anche con un disco guasto.

### 3. Quando citarlo nella prova
When describing server storage in the hardware or fault tolerance section.

### 4. Frase/paragrafo pronto per la prova
I dischi dei server sono configurati in RAID 5 per garantire la tolleranza ai guasti: in caso di rottura di un disco, i dati vengono ricostruiti automaticamente grazie alla parità distribuita.

### 5. Errori da evitare
- RAID 5 parity is DISTRIBUTED across all disks, not on one dedicated disk (that's RAID 4)
- RAID is NOT a backup — it protects against disk failure, not against deletion/ransomware/fire
- Always specify which RAID level, don't just say "RAID"

---

## Backup (completo, incrementale, differenziale)

### 1. Explanation in English
Backup = copying data to a separate location for recovery. Full backup copies everything. Incremental copies only changes since last backup (any type). Differential copies changes since last full backup. Always store backups both locally (NAS) and offsite (cloud).

### 2. Definizione in italiano
Il backup è la copia dei dati su un supporto separato per consentirne il ripristino in caso di perdita. Si distinguono: backup completo (copia integrale), incrementale (solo le modifiche dall'ultimo backup) e differenziale (modifiche dall'ultimo backup completo).

### 3. Quando citarlo nella prova
Always — every exam scenario needs a backup strategy in the fault tolerance section.

### 4. Frase/paragrafo pronto per la prova
Si prevede una politica di backup con backup completo settimanale e backup incrementali giornalieri. I dati vengono salvati sia su NAS locale per il ripristino rapido, sia su cloud per garantire la protezione in caso di disastro fisico (incendio, allagamento).

### 5. Errori da evitare
- Never mention only local backup or only cloud backup — always both
- Don't confuse RAID with backup — RAID protects against disk failure, backup protects against data loss
- Specify the schedule (settimanale/giornaliero), don't just say "si effettuano backup"

---

## NAS vs SAN

### 1. Explanation in English
NAS = a storage box on the normal network, accessed via file-sharing protocols. Simple, cheap, good for file sharing and backup. SAN = a separate dedicated storage network using Fibre Channel/iSCSI, servers see disks as local. Faster, expensive, for databases and critical apps. Small/medium company → NAS. Large company with heavy DB → SAN.

### 2. Definizione in italiano
Il NAS (Network Attached Storage) è un dispositivo di archiviazione collegato alla rete aziendale, accessibile tramite protocolli di condivisione file. La SAN (Storage Area Network) è una rete dedicata allo storage ad alte prestazioni, utilizzata per database e applicazioni critiche.

### 3. Quando citarlo nella prova
Hardware section (NAS/SAN as device) and fault tolerance section (centralized storage + backup destination).

### 4. Frase/paragrafo pronto per la prova
Per lo storage centralizzato si adotta un NAS con dischi in configurazione RAID 5, utilizzato sia per la condivisione dei file aziendali sia come destinazione per i backup locali.

### 5. Errori da evitare
- Don't use NAS and SAN interchangeably — they're different architectures
- NAS = file-level access on normal network; SAN = block-level access on dedicated network
- For most exam scenarios, NAS is sufficient — only mention SAN if the scenario involves large databases or high-performance requirements

---

## Dual ISP (doppia connettività Internet)

### 1. Explanation in English
Two Internet connections from different providers. If one goes down, the other keeps the company online. The firewall/router handles failover (automatic switchover) or load balancing (using both simultaneously).

### 2. Definizione in italiano
La doppia connettività Internet prevede due collegamenti WAN con ISP differenti, configurati in modalità failover o load balancing, per garantire la continuità dell'accesso a Internet.

### 3. Quando citarlo nella prova
Fault tolerance section, whenever the scenario requires high availability or continuous Internet access.

### 4. Frase/paragrafo pronto per la prova
Per garantire la continuità della connessione a Internet, si prevedono due collegamenti WAN con ISP differenti. Il firewall è configurato in modalità failover: in caso di guasto della linea principale, il traffico viene automaticamente dirottato sulla linea secondaria.

### 5. Errori da evitare
- Say "ISP differenti" (different providers), not just "two connections" — if both are from the same provider and their infrastructure fails, both go down
- Specify failover or load balancing — don't just say "two ISPs"

---

## Disaster Recovery (RPO / RTO)

### 1. Explanation in English
Disaster Recovery is the plan and infrastructure to restore operations after a catastrophic event. Two key metrics: RPO (Recovery Point Objective) = max acceptable data loss in time; RTO (Recovery Time Objective) = max acceptable downtime. Cloud-based DR allows restoring systems at a remote site.

### 2. Definizione in italiano
Il Disaster Recovery è l'insieme di procedure e infrastrutture per il ripristino dell'operatività aziendale in caso di evento catastrofico. L'RPO (Recovery Point Objective) indica la massima perdita di dati accettabile, l'RTO (Recovery Time Objective) indica il tempo massimo di ripristino.

### 3. Quando citarlo nella prova
Fault tolerance section, especially when the scenario involves critical services, data protection, or business continuity.

### 4. Frase/paragrafo pronto per la prova
Il piano di disaster recovery prevede il ripristino dei servizi critici in caso di evento catastrofico. I backup vengono replicati su cloud con un RPO di 24 ore (perdita massima di un giorno di dati) e un RTO di 4 ore (tempo massimo per il ripristino operativo). Questo garantisce la continuità aziendale anche in caso di distruzione fisica dell'infrastruttura locale.

### 5. Errori da evitare
- Don't just say "disaster recovery" without mentioning RPO and RTO — your strict professor will expect them
- Don't confuse backup with DR — backup is one component of DR, but DR also includes the plan, procedures, and target infrastructure
- Always mention cloud as the DR destination — restoring in the same building that burned down doesn't help

---

## Restore vs Recovery

### 1. Explanation in English
Restore = retrieving data from a backup and putting it back (data-level operation). Recovery = the full process of getting the system operational again, including restore + restarting services + reconfiguring + verifying (system-level operation). RPO relates to restore (how recent is the backup?), RTO relates to recovery (how long until fully operational?).

### 2. Definizione in italiano
Il ripristino dei dati (restore) consiste nel recupero dei dati da un backup. Il ripristino operativo (recovery) è il processo completo che comprende il restore, la riconfigurazione dei servizi e la verifica del funzionamento dell'infrastruttura.

### 3. Quando citarlo nella prova
In the fault tolerance / disaster recovery section, to show you understand the difference and can use RPO/RTO correctly.

### 4. Frase/paragrafo pronto per la prova
In caso di guasto, il ripristino dei dati (restore) avviene a partire dall'ultimo backup disponibile, mentre il ripristino operativo (recovery) comprende anche la riconfigurazione dei servizi e la verifica del corretto funzionamento dell'infrastruttura.

### 5. Errori da evitare
- Don't use restore and recovery interchangeably — restore is one step inside recovery
- Always connect RPO to restore (data loss) and RTO to recovery (downtime)

---

## FTP / SFTP / FTPS

### 1. Explanation in English
FTP (File Transfer Protocol) transfers files between client and server, but sends data and credentials unencrypted — never use plain FTP. FTPS = FTP over TLS (encrypted). SFTP = file transfer over SSH (encrypted). In the exam, always mention SFTP or FTPS, never plain FTP.

### 2. Definizione in italiano
Il protocollo FTP consente il trasferimento di file tra client e server, ma non prevede cifratura. Per garantire la sicurezza, si utilizzano le varianti SFTP (trasferimento file su canale SSH cifrato) o FTPS (FTP con cifratura TLS).

### 3. Quando citarlo nella prova
When the scenario involves file transfer between locations, departments, or remote users.

### 4. Frase/paragrafo pronto per la prova
Il trasferimento dei file avviene tramite protocollo SFTP, che garantisce la cifratura dei dati e delle credenziali durante la trasmissione.

### 5. Errori da evitare
- NEVER mention plain FTP — it's insecure. Always say SFTP or FTPS
- Don't confuse SFTP (SSH-based) with FTPS (TLS-based) — both are valid, SFTP is more common
- Don't forget: FTP uses port 21, SFTP uses port 22 (SSH), FTPS uses port 990 or 443

---

## Wi-Fi security (WPA2-Enterprise / RADIUS / MDM)

### 1. Explanation in English
Company Wi-Fi uses WPA2-Enterprise (or WPA3), where each user authenticates with personal credentials via a RADIUS server that checks against Active Directory. This replaces the shared-password approach (WPA2-Personal) used at home. Mobile devices are managed via MDM (Mobile Device Management) for remote policy enforcement, app management, and remote wipe. Wireless devices go on a dedicated VLAN with ACLs restricting access.

Authentication chain: User → Access Point → RADIUS → Active Directory → approved/denied.

### 2. Definizione in italiano
La rete wireless aziendale utilizza WPA2-Enterprise con autenticazione tramite server RADIUS integrato con Active Directory. L'MDM (Mobile Device Management) consente la gestione centralizzata dei dispositivi mobili. Il traffico wireless è isolato su una VLAN dedicata.

### 3. Quando citarlo nella prova
Any scenario mentioning tablets, smartphones, Wi-Fi, mobile employees, BYOD, or guest access.

### 4. Frase/paragrafo pronto per la prova
La rete wireless aziendale utilizza il protocollo WPA2-Enterprise con autenticazione tramite server RADIUS, integrato con Active Directory, per garantire che ogni utente acceda con le proprie credenziali personali. I dispositivi mobili (tablet e smartphone) vengono gestiti tramite una soluzione MDM che consente l'applicazione centralizzata di policy di sicurezza, l'installazione remota di applicazioni e la cancellazione dei dati in caso di furto o smarrimento. Il traffico wireless è isolato su una VLAN dedicata, con ACL che limitano l'accesso alle sole risorse autorizzate.

### 5. Errori da evitare
- NEVER say WPA2-Personal (shared password) for a company — always WPA2-Enterprise
- Never say WEP — it's obsolete and broken
- Don't forget the RADIUS → Active Directory chain — the AP doesn't check credentials itself
- Don't put wireless devices on the same VLAN as servers — always a dedicated VLAN
- If the scenario mentions guests/visitors, add a separate guest VLAN with Internet-only access

---

## WLC (Wireless LAN Controller)

### 1. Explanation in English
A WLC manages multiple access points centrally: configuration, security policies, channel optimization, and user roaming. Use it when the scenario has multiple APs (medium/large company, multiple floors). A small office with one AP doesn't need one.

### 2. Definizione in italiano
Il Wireless LAN Controller (WLC) consente la gestione centralizzata di tutti gli access point aziendali, uniformando le configurazioni di sicurezza, ottimizzando i canali radio e garantendo il roaming trasparente degli utenti.

### 3. Quando citarlo nella prova
When the scenario involves multiple access points, multiple floors/buildings, or a medium-to-large company with wireless devices.

### 4. Frase/paragrafo pronto per la prova
Gli access point vengono gestiti centralmente tramite un Wireless LAN Controller (WLC), che consente la configurazione uniforme delle policy di sicurezza, l'ottimizzazione dei canali radio e il roaming trasparente degli utenti tra i diversi punti di accesso.

### 5. Errori da evitare
- Don't mention WLC for a small office with one access point — it's overkill
- Don't confuse WLC with the access point itself — the WLC manages APs, it doesn't replace them

---

## RADIUS

### 1. Explanation in English
RADIUS (Remote Authentication Dial-In User Service) is an authentication server. In a company Wi-Fi setup (WPA2-Enterprise), the access point forwards user credentials to RADIUS, which verifies them. RADIUS can work standalone with its own user database, or integrated with Active Directory (preferred in larger companies to avoid managing users in two places).

### 2. Definizione in italiano
Il server RADIUS gestisce l'autenticazione centralizzata degli utenti, in particolare per l'accesso alla rete wireless in modalità WPA2-Enterprise. Può operare con un database locale o integrato con Active Directory.

### 3. Quando citarlo nella prova
When the scenario involves Wi-Fi, WPA2-Enterprise, or network access control. Almost always paired with wireless security.

### 4. Frase/paragrafo pronto per la prova
L'autenticazione alla rete wireless avviene tramite server RADIUS integrato con Active Directory. In questo modo, ogni utente accede con le proprie credenziali di dominio, garantendo il controllo centralizzato degli accessi e la tracciabilità delle connessioni.

### 5. Errori da evitare
- Don't say "RADIUS checks passwords" — say "RADIUS verifica le credenziali" or "gestisce l'autenticazione"
- If the scenario has AD, always integrate RADIUS with AD — don't leave them disconnected
- RADIUS is the server, not the protocol for Wi-Fi encryption (that's WPA2)

---

## Fiber optic vs Ethernet copper

### 1. Explanation in English
Fiber optic (fibra ottica) is used for high-speed backbone connections: between switches, between buildings, server-to-switch uplinks, WAN/Internet. Ethernet copper (UTP Cat.5e/Cat.6) is used for end-device connections (PCs, printers). Know when to use each, don't go deeper.

### 2. Definizione in italiano
La fibra ottica viene utilizzata per i collegamenti ad alta velocità del backbone di rete (tra switch, tra edifici, uplink verso i server). I cavi in rame UTP Cat.5e/Cat.6 vengono utilizzati per il collegamento dei dispositivi terminali.

### 3. Quando citarlo nella prova
Hardware section, when describing cabling infrastructure.

### 4. Frase/paragrafo pronto per la prova
Il cablaggio strutturato prevede fibra ottica per i collegamenti dorsali (backbone) tra gli switch di piano e tra gli edifici, e cavi UTP Cat.6 per il collegamento dei dispositivi terminali alle prese di rete.

### 5. Errori da evitare
- Don't use fiber for everything — it's expensive and unnecessary for PC-to-switch connections
- Don't forget to mention cabling type in the hardware section — it shows architectural awareness

---

## VPN gateway / VPN client-to-site flow

### 1. Explanation in English
The VPN gateway is the company's ASA firewall — not a separate device. When a remote employee connects via VPN client-to-site: (1) VPN client software on laptop connects over Internet to the ASA, (2) ASA authenticates user against AD (possibly via RADIUS + MFA), (3) ASA creates an encrypted tunnel, (4) laptop gets an internal IP and can access LAN resources as if physically connected. The firewall handles VPN because it's already the front door between Internet and internal network.

### 2. Definizione in italiano
Il firewall ASA funge da VPN gateway, ovvero il dispositivo che gestisce e termina le connessioni VPN. L'utente remoto si collega tramite un software VPN client, viene autenticato e ottiene un tunnel cifrato verso la rete aziendale.

### 3. Quando citarlo nella prova
When describing remote access for employees working from home or in mobilità.

### 4. Frase/paragrafo pronto per la prova
I dipendenti remoti accedono alla rete aziendale tramite VPN client-to-site. Il firewall ASA funge da VPN gateway, autenticando gli utenti tramite Active Directory e stabilendo un tunnel cifrato. In questo modo, il dispositivo remoto ottiene un indirizzo IP interno e può accedere alle risorse aziendali come se fosse fisicamente collegato alla rete locale.

### 5. Errori da evitare
- VPN gateway is NOT a separate device — it's the firewall (ASA) performing that role
- The user's device only runs VPN client software, it doesn't manage the tunnel
- Don't forget authentication: VPN without AD/MFA is incomplete in the exam

---

## IPsec

### 1. Explanation in English
IPsec (Internet Protocol Security) is the protocol suite that encrypts VPN tunnels at Layer 3. It provides confidentiality (encryption), integrity (data not modified), and authentication (identity verified). Tunnel mode encrypts the entire packet (used in VPNs). Transport mode encrypts only the payload.

### 2. Definizione in italiano
IPsec è una suite di protocolli che opera a livello 3 (IP) per garantire la cifratura, l'integrità e l'autenticazione del traffico di rete. Viene utilizzato nei tunnel VPN per proteggere le comunicazioni tra sedi o tra utenti remoti e la rete aziendale.

### 3. Quando citarlo nella prova
When describing VPN (both client-to-site and site-to-site). Just add "tramite protocollo IPsec" when mentioning VPN tunnels.

### 4. Frase/paragrafo pronto per la prova
Le connessioni VPN utilizzano il protocollo IPsec in modalità tunnel per garantire la cifratura, l'integrità e l'autenticazione del traffico tra le sedi aziendali e i dispositivi remoti.

### 5. Errori da evitare
- Don't explain IPsec in deep detail — just say "tunnel VPN cifrato tramite IPsec"
- Don't confuse IPsec (VPN encryption) with TLS (web/application encryption)
- IPsec works at Layer 3 (IP), TLS works at Layer 4-7 (application)

---

## Firma digitale (Digital Signature)

### 1. Explanation in English
A digital signature proves who sent a document and that it wasn't modified. The sender hashes the document (SHA-256), encrypts the hash with their private key (= the signature). The receiver decrypts with the sender's public key and compares hashes. Key distinction: encryption uses receiver's public key (hides content), signature uses sender's private key (proves identity).

### 2. Definizione in italiano
La firma digitale garantisce l'autenticità e l'integrità di un documento. Il mittente calcola un hash del documento e lo cifra con la propria chiave privata. Il destinatario verifica la firma decifrandola con la chiave pubblica del mittente e confrontando l'hash.

### 3. Quando citarlo nella prova
When the scenario involves legal documents, contracts, PEC, official communications, or regulatory compliance.

### 4. Frase/paragrafo pronto per la prova
Per garantire l'autenticità e l'integrità dei documenti ufficiali si utilizza la firma digitale. Il documento viene sottoposto a una funzione di hash (SHA-256) e il risultato viene cifrato con la chiave privata del mittente. Il destinatario può verificare la firma utilizzando la chiave pubblica del mittente, confermando sia l'identità del firmatario sia l'integrità del documento.

### 5. Errori da evitare
- Don't confuse firma digitale (sender's private key) with cifratura (receiver's public key) — opposite operations
- Don't forget to mention the hash function (SHA-256)
- Firma digitale proves identity + integrity, NOT confidentiality — the document content is still readable

---

## Attacchi e contromisure

### 1. Sniffing
**Attacco:** L'attaccante intercetta il traffico di rete per leggere dati non cifrati (password, email, file).
**Contromisure:** Cifratura (HTTPS/TLS, VPN/IPsec, SFTP), segmentazione rete (VLAN), uso di switch (non hub).

### 2. Man in the Middle (MITM)
**Attacco:** L'attaccante si interpone tra due parti comunicanti, intercettando e potenzialmente modificando il traffico.
**Contromisure:** HTTPS/TLS con certificati digitali (verificano l'identità del server), VPN, MFA.

### 3. Replay
**Attacco:** L'attaccante cattura un messaggio di autenticazione valido e lo ritrasmette per ottenere accesso non autorizzato.
**Contromisure:** Kerberos (ticket con timestamp che scadono), TLS (chiavi di sessione uniche), token OTP/MFA (codici monouso).

### 4. Furto di credenziali
**Attacco:** Sottrazione di username/password tramite phishing, keylogger, brute force o violazione di database.
**Contromisure:** MFA, GPO per policy password complesse, cifratura delle credenziali, Kerberos (password mai trasmesse in rete).

### Frase/paragrafo pronto per la prova (intera sezione attacchi)
Per mitigare gli attacchi di sniffing e Man in the Middle, tutto il traffico sensibile viene cifrato tramite protocolli TLS/HTTPS e VPN con IPsec. L'utilizzo di certificati digitali consente di verificare l'identità dei server, prevenendo attacchi MITM. Il protocollo Kerberos, con ticket temporanei e timestamp, previene gli attacchi di tipo replay. Il furto di credenziali viene contrastato mediante autenticazione a più fattori (MFA), policy di complessità delle password imposte tramite GPO e la cifratura delle credenziali in transito e a riposo.

### Errori da evitare
- Don't just list attacks without matching contromisure — always pair them
- Don't say "si usa un firewall" as the only mitigation — be specific about WHICH attack each technology mitigates
- Don't forget that Kerberos specifically prevents replay attacks (timestamps + ticket expiration)

---

## MFA (Multi-Factor Authentication)

### 1. Explanation in English
Authentication using two or more factors from different categories: (1) something you know (password/PIN), (2) something you have (phone with OTP app, token, smart card), (3) something you are (fingerprint, face — biometria). Must be from DIFFERENT categories — password + PIN is NOT MFA. Password + OTP IS MFA. Prevents access even if credentials are stolen.

### 2. Definizione in italiano
L'autenticazione a più fattori (MFA) richiede almeno due fattori di autenticazione di categoria diversa: qualcosa che l'utente conosce (password), qualcosa che possiede (smartphone con app OTP o token) e/o qualcosa che è (biometria). Garantisce la sicurezza anche in caso di compromissione di uno dei fattori.

### 3. Quando citarlo nella prova
VPN access, remote workers, admin accounts, sensitive services, and as a mitigation against furto di credenziali.

### 4. Frase/paragrafo pronto per la prova
L'accesso remoto alla rete aziendale richiede l'autenticazione a più fattori (MFA), che combina le credenziali di dominio (qualcosa che l'utente conosce) con un codice OTP generato da un'applicazione sullo smartphone (qualcosa che l'utente possiede). In questo modo, anche in caso di furto delle credenziali, l'accesso non autorizzato viene impedito.

### 5. Errori da evitare
- Password + PIN is NOT MFA — both are "something you know"
- Don't just say "si usa MFA" — specify which factors (e.g., credenziali + OTP)
- Don't limit MFA to just VPN — mention it for any sensitive access

---

## Web server (Apache / Nginx / IIS)

### 1. Explanation in English
A web server is the software that serves web pages to users' browsers. The main options: **Apache** and **Nginx** run on Linux, **IIS** runs on Windows Server. Apache is the classic choice, Nginx is faster for high traffic / load balancing, IIS integrates with Microsoft environments. For the exam, just pick one and justify it briefly.

### 2. Definizione in italiano
Il web server è il software che gestisce le richieste HTTP/HTTPS e restituisce le pagine web ai client. Apache e Nginx operano su sistemi Linux, IIS su Windows Server.

### 3. Quando citarlo nella prova
Software section, whenever the scenario includes a public or internal website.

### 4. Frase/paragrafo pronto per la prova
Il sito web aziendale viene ospitato su un server Linux con web server Apache (o Nginx), collocato nella DMZ. Il web server è configurato per accettare esclusivamente connessioni HTTPS sulla porta 443, con certificato TLS rilasciato da una Certification Authority per garantire la cifratura del traffico.

### 5. Errori da evitare
- Don't just say "web server" — name the software (Apache, Nginx, or IIS)
- Don't forget to specify the OS: Linux for Apache/Nginx, Windows for IIS
- The web server goes in the DMZ, the database does NOT

---

## Database server (MySQL / PostgreSQL / SQL Server)

### 1. Explanation in English
The database server stores and manages the application's data. MySQL and PostgreSQL run on Linux (open source). SQL Server is Microsoft's option (runs on Windows Server, integrates with AD). The database NEVER goes in the DMZ — it sits in the internal server zone, behind the firewall. The web server in the DMZ connects to the database through the firewall, which allows only the specific database port.

### 2. Definizione in italiano
Il server database gestisce l'archiviazione e l'interrogazione dei dati applicativi. MySQL e PostgreSQL operano su Linux, SQL Server su Windows. Il database è collocato nella zona server interna, mai nella DMZ.

### 3. Quando citarlo nella prova
Software section, whenever there's a web application, internal application, or data management need.

### 4. Frase/paragrafo pronto per la prova
Il database (MySQL/PostgreSQL) è installato su un server dedicato nella rete interna, separato dalla DMZ. Il firewall consente al web server nella DMZ di comunicare con il database esclusivamente sulla porta del servizio (es. porta 3306 per MySQL), impedendo qualsiasi altro traffico. In questo modo, anche in caso di compromissione del web server, l'accesso diretto al database è impedito.

### 5. Errori da evitare
- NEVER put the database in the DMZ — it's internal, behind the firewall
- Always specify which DBMS (MySQL, PostgreSQL, SQL Server), don't just say "database"
- Mention the firewall rule that allows web server → database on the specific port only

---

## Load balancing

### 1. Explanation in English
A load balancer distributes incoming traffic across multiple servers so no single server is overloaded. If one server goes down, the load balancer sends traffic to the remaining ones. Can be a dedicated hardware appliance or software (e.g., Nginx can also act as a load balancer). Used when traffic is high or availability is critical.

### 2. Definizione in italiano
Il load balancer distribuisce il traffico in ingresso tra più server, garantendo prestazioni ottimali e continuità del servizio. In caso di guasto di un server, il traffico viene reindirizzato automaticamente ai server rimanenti.

### 3. Quando citarlo nella prova
When the scenario involves high traffic, many users, or requires high availability for web services.

### 4. Frase/paragrafo pronto per la prova
Per gestire elevati volumi di traffico e garantire la disponibilità del servizio web, si implementa un load balancer che distribuisce le richieste tra più web server. In caso di guasto di un server, il load balancer reindirizza automaticamente il traffico verso i server attivi, garantendo la continuità del servizio.

### 5. Errori da evitare
- Don't mention load balancing for a small company with low traffic — it's overkill
- Don't confuse load balancing (distributing traffic) with failover (switching to backup)
- Load balancing implies you need multiple servers — mention that in the hardware section

---

## HTTPS / TLS / Certificates clarification

### 1. Explanation in English
HTTPS = HTTP + TLS. TLS is the encryption protocol, HTTPS is the result of applying it to web traffic. A TLS certificate (issued by a Certification Authority) is required — it proves the server's identity and enables encryption. Without the certificate, HTTPS doesn't work. So when you say HTTPS in the exam, also mention the certificate — they go together.

### 2. Definizione in italiano
Il protocollo HTTPS utilizza TLS per cifrare il traffico tra il browser e il web server. Per abilitare HTTPS è necessario un certificato TLS rilasciato da una Certification Authority (CA), che garantisce l'identità del server e la cifratura della comunicazione.

### 3. Quando citarlo nella prova
Any web server, any service exposed to users (internal or external).

### 4. Frase/paragrafo pronto per la prova
Il traffico web è protetto tramite protocollo HTTPS con certificato TLS rilasciato da una Certification Authority, garantendo la cifratura della comunicazione e l'autenticità del server.

### 5. Errori da evitare
- Don't say just "HTTPS" without mentioning the TLS certificate — they're inseparable
- Don't confuse TLS (current standard) with SSL (obsolete predecessor) — always say TLS
- HTTPS is port 443, HTTP is port 80 — in the exam, block port 80 or redirect to 443

---

## DNS internal vs external

### 1. Explanation in English
Internal DNS: runs inside the company network, resolves internal hostnames (e.g., server-db.azienda.local → 192.168.1.10) and is critical for Active Directory (locating Domain Controllers). External DNS: managed by domain registrar or hosting provider, resolves the public domain (www.azienda.it → public IP) for Internet users.

### 2. Definizione in italiano
Il DNS interno risolve i nomi degli host all'interno della rete aziendale ed è indispensabile per il funzionamento di Active Directory. Il DNS esterno, gestito dal provider o dal registrar del dominio, consente la risoluzione del nome di dominio pubblico dell'azienda da parte degli utenti su Internet.

### 3. Quando citarlo nella prova
Software section. Mention internal DNS for AD, external DNS for public website.

### 4. Frase/paragrafo pronto per la prova
Il servizio DNS interno gestisce la risoluzione dei nomi all'interno del dominio aziendale ed è integrato con Active Directory per la localizzazione dei Domain Controller. Per il sito web pubblico, la risoluzione del dominio viene gestita da un DNS esterno presso il provider.

### 5. Errori da evitare
- Don't say DNS is only external — internal DNS is critical for AD
- Don't forget to mention both internal and external when the scenario has both AD and a public website

---

## Subnetting / Subnet mask / Wildcard mask

### 1. Explanation in English

**Subnet mask:** defines which part of an IP address is network vs host. Written as 255.255.255.0 or in CIDR notation as /24. In binary: 1s = network, 0s = host.

**Key masks to memorize:**
- /24 = 255.255.255.0 → 254 usable hosts (jump = 256)
- /25 = 255.255.255.128 → 126 hosts (jump = 128)
- /26 = 255.255.255.192 → 62 hosts (jump = 64)
- /27 = 255.255.255.224 → 30 hosts (jump = 32)
- /28 = 255.255.255.240 → 14 hosts (jump = 16)
- /29 = 255.255.255.248 → 6 hosts (jump = 8)
- /30 = 255.255.255.252 → 2 hosts (jump = 4)

**Formula:** usable hosts = 2^(host bits) - 2

**Fast subnet calculation:** jump = 256 - last octet of mask. Subnets start at multiples of the jump.

**Wildcard mask:** inverse of subnet mask (255.255.255.255 - mask). Used in ACLs and OSPF. In wildcard: 0 = must match, 1 = don't care.

**Exam tip:** use /24 for each VLAN unless the traccia asks for optimized subnetting. Don't overcomplicate.

### 2. Definizione in italiano
La subnet mask (maschera di sottorete) definisce quale porzione dell'indirizzo IP identifica la rete e quale l'host. La notazione CIDR (es. /24) indica il numero di bit dedicati alla parte di rete. La wildcard mask è l'inverso della subnet mask e viene utilizzata nella configurazione delle ACL.

### 3. Quando citarlo nella prova
Piano di indirizzamento section — always. Every exam answer needs an IP/subnet plan.

### 4. Frase/paragrafo pronto per la prova
Il piano di indirizzamento prevede l'utilizzo di indirizzi IP privati di classe C (192.168.x.0/24) per le reti interne. Ogni VLAN è associata a una sottorete dedicata con maschera /24 (255.255.255.0), che consente fino a 254 host utilizzabili. Il gateway di ciascuna sottorete è assegnato al primo indirizzo disponibile (es. 192.168.10.1). I server ricevono indirizzi IP statici, mentre i client ottengono gli indirizzi tramite DHCP.

### 5. Errori da evitare
- Don't forget to subtract 2 from total addresses (network address + broadcast)
- Don't assign the network address (.0) or broadcast address (.255 for /24) to devices
- Gateway is typically .1 of each subnet
- Servers get static IPs, clients get DHCP — always mention this distinction
- When the exam asks for subnetting calculation, show: network address, first/last usable, broadcast, mask
