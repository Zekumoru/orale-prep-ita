# Sistemi e Reti — Oral Study Guide

## 1. Core networking

### VLAN and subnetting

**What it is:**
A VLAN (Virtual LAN) creates a logical Layer 2 segment (livello 2), while a subnet defines Layer 3 IP addressing (livello 3). Each VLAN normally has its own subnet; communication between VLANs requires a Layer 3 switch or router, and IEEE 802.1Q tags frames carried over trunk links.
**Why it matters:**
Segmentation limits broadcast domains and, with ACLs at the routing point, isolates departments and services for security.
**Key points to remember:**
- Access ports carry one VLAN without tags; trunks carry multiple tagged VLANs. 802.1Q is not limited to router-on-a-stick.
- Inter-VLAN routing occurs on a Layer 3 device. Usable hosts = `2^(host bits) - 2`; `/24` gives 254 hosts and `/30` gives 2.
**Common mistakes to avoid:**
- Never mention a VLAN without its subnet, call VLANs only an efficiency feature, or imply that a Layer 2 switch routes between them.
- Do not assign network or broadcast addresses; servers normally use static IPs, while clients use DHCP.
**Oral answer (Italian):**
> Una VLAN separa logicamente il traffico a livello 2 e a ogni VLAN associo una sottorete IP distinta. Se due VLAN devono comunicare, serve uno switch di livello 3 o un router, dove posso applicare delle ACL. Sui collegamenti trunk uso lo standard 802.1Q per identificare la VLAN dei frame.

### DMZ

**What it is:**
A DMZ (zona demilitarizzata) is a separate network zone for services reachable from the Internet. A public web server belongs there; the database remains in the internal server network and accepts only the necessary connection from the web server through the firewall.
**Why it matters:**
If a public server is compromised, the separation prevents direct access to the internal LAN and reduces the attacker's possible movement.
**Key points to remember:**
- Internet → DMZ may allow HTTPS on TCP 443; Internet → LAN is blocked.
- DMZ → LAN permits only a required flow, such as web server → MySQL on TCP 3306.
**Common mistakes to avoid:**
- Never place the database in the DMZ or describe the DMZ as if it were the firewall itself.
- Do not say only “the firewall protects it”: state the source, destination, direction, and port.
**Oral answer (Italian):**
> La DMZ è una zona separata dalla rete interna dove colloco i servizi pubblici, per esempio il web server. Il database invece resta nella LAN interna. Il firewall permette solo i flussi necessari, così un eventuale attacco al server pubblico non dà accesso diretto ai dati aziendali.

### Firewall and ACL

**What it is:**
A firewall controls traffic between security zones. Its ACLs (Access Control List) contain ordered allow/deny rules based on protocol, source IP, destination IP, port, and traffic direction; ACLs can also filter inter-VLAN traffic on a Layer 3 switch.
**Why it matters:**
It enforces least privilege at network level instead of treating every reachable host and service as trusted.
**Key points to remember:**
- State the rule direction: Internet → DMZ, DMZ → LAN, LAN → Internet, or VLAN → VLAN.
- Permit only required ports; deny unsolicited Internet → LAN traffic. LAN → Internet commonly uses NAT.
**Common mistakes to avoid:**
- “Use a firewall” is incomplete unless you explain where it sits and exactly what it filters.
- Do not assume an ACL encrypts traffic; it filters traffic, while TLS or IPsec provides encryption.
**Oral answer (Italian):**
> Il firewall separa le diverse zone di rete e applica ACL precise. Una regola considera sorgente, destinazione, protocollo, porta e direzione. Per esempio, da Internet verso la DMZ permetto solo HTTPS sulla porta 443, mentre l'accesso diretto alla LAN rimane bloccato.

### NAT

**What it is:**
NAT (Network Address Translation) rewrites IP addresses, commonly translating private internal addresses into one or more public addresses at the network edge. PAT additionally distinguishes many simultaneous connections by transport-layer ports.
**Why it matters:**
It lets private-addressed hosts reach external networks without assigning a public IPv4 address to every device.
**Key points to remember:**
- Private → public translation normally occurs on the edge router or firewall.
- NAT conserves IPv4 addresses, but it is not encryption and is not a substitute for firewall policy.
**Common mistakes to avoid:**
- Do not claim NAT alone secures data or authenticates users.
- Do not confuse address translation with routing or with a VPN tunnel.
**Oral answer (Italian):**
> Il NAT traduce gli indirizzi privati della rete interna in un indirizzo pubblico quando i client accedono a Internet. Di solito viene eseguito dal firewall o dal router di confine. È utile per l'indirizzamento IPv4, ma non cifra il traffico e non sostituisce le regole di sicurezza.

### DNS

**What it is:**
DNS (Domain Name System) is both the protocol for resolving names to IP addresses and the service implemented by DNS servers. Internal DNS resolves company hosts and lets Active Directory clients locate Domain Controllers; external DNS publishes the company's public domain.
**Why it matters:**
Users and applications depend on stable names, and an AD domain cannot operate correctly if clients cannot discover its services through DNS.
**Key points to remember:**
- Internal DNS supports host resolution and AD service records; external DNS maps public names to public services.
- Redundant DNS service avoids making name resolution and domain login a single point of failure.
**Common mistakes to avoid:**
- Do not describe DNS as only a website feature or omit its role in Active Directory.
- Do not confuse the DNS protocol/service with the physical or virtual server that runs it.
**Oral answer (Italian):**
> Il DNS è sia un protocollo sia un servizio: traduce i nomi in indirizzi IP. Il DNS interno risolve i nomi aziendali ed è essenziale per trovare i Domain Controller di Active Directory. Il DNS esterno, invece, pubblica il dominio accessibile da Internet.

### DHCP

**What it is:**
DHCP (Dynamic Host Configuration Protocol) automatically supplies clients with an IP address, subnet mask, default gateway, DNS servers, and a lease time. Servers and network appliances normally retain static addresses or controlled reservations.
**Why it matters:**
It centralizes client configuration, reduces manual errors, and makes address reuse manageable.
**Key points to remember:**
- DHCP uses UDP ports 67 and 68; broadcasts may require a DHCP relay across subnets.
- Each VLAN needs an appropriate address pool, while gateways and servers stay predictable.
**Common mistakes to avoid:**
- Do not assign ordinary dynamic addresses to critical servers without a reservation strategy.
- Do not confuse DHCP, which assigns configuration, with DNS, which resolves names.
**Oral answer (Italian):**
> Il DHCP assegna automaticamente ai client l'indirizzo IP e gli altri parametri, come gateway, maschera e DNS. In questo modo evito configurazioni manuali ed errori. I server, invece, mantengono indirizzi statici o prenotazioni perché devono essere sempre raggiungibili allo stesso indirizzo.

## 2. Authentication and identity management

### Active Directory

**What it is:**
Active Directory (AD) is Microsoft's directory service for centrally managing users, groups, computers, and resources in a Windows domain. It uses LDAP for directory queries and management, Kerberos for authentication and SSO, DNS for service discovery, and GPOs for centrally enforced policies.
**Why it matters:**
It provides consistent identity, authorization, and security policy instead of separate accounts and configurations on every machine.
**Key points to remember:**
- LDAP, Kerberos, and DNS have different roles; GPOs apply settings to domain users and computers.
- AD runs on Domain Controllers and supports centralized access control and auditing.
**Common mistakes to avoid:**
- Never define AD only as “centralized authentication”: name LDAP, Kerberos, DNS, and GPO.
- Do not confuse LDAP directory operations with Kerberos authentication.
**Oral answer (Italian):**
> Active Directory gestisce in modo centralizzato utenti, gruppi, computer e risorse del dominio. Usa LDAP per interrogare la directory, Kerberos per autenticazione e Single Sign-On, e DNS per trovare i servizi di dominio. Le GPO permettono poi di applicare regole uniformi ai dispositivi.

### Domain Controller

**What it is:**
A Domain Controller (DC) is a Windows Server running Active Directory Domain Services. It stores and replicates directory data, handles Kerberos authentication, answers LDAP requests, and distributes Group Policies.
**Why it matters:**
At least two DCs provide continuity if one server fails or is unavailable for maintenance.
**Key points to remember:**
- A DC is a server role, not a special standalone appliance.
- Multiple DCs replicate directory information and remove a major authentication single point of failure.
**Common mistakes to avoid:**
- Do not propose only one DC for an organization that depends on the domain.
- Do not reduce a DC to a database server; it also authenticates and applies domain policy.
**Oral answer (Italian):**
> Il Domain Controller è un server Windows su cui è installato Active Directory. Gestisce gli account, l'autenticazione Kerberos, le richieste LDAP e le GPO. Ne prevedo almeno due, perché con un solo server l'autenticazione diventerebbe un punto singolo di guasto.

### Kerberos and SSO

**What it is:**
Kerberos is the ticket-based authentication protocol used by Active Directory. After the initial authentication, the user receives time-limited tickets and SSO (Single Sign-On) grants access to authorized domain services without repeatedly sending credentials; passwords do not travel over the network.
**Why it matters:**
It improves usability while reducing password exposure and limiting replay through timestamps and ticket expiration.
**Key points to remember:**
- The client first uses DNS to locate a Domain Controller, then authenticates and obtains tickets.
- SSO means protocol-level trust across authorized services, not browser password storage.
**Common mistakes to avoid:**
- Do not over-explain the complete TGT/KDC exchange; “ticket-based, time-limited, no passwords on the network” is enough orally.
- Do not forget Kerberos's dependency on correct DNS and synchronized time.
**Oral answer (Italian):**
> Kerberos usa ticket temporanei per autenticare l'utente nel dominio. Dopo il primo accesso, il Single Sign-On permette di usare le risorse autorizzate senza reinserire ogni volta la password. La password non viaggia sulla rete e la scadenza dei ticket aiuta anche contro gli attacchi replay.

### RADIUS

**What it is:**
RADIUS centralizes authentication, authorization, and accounting for network access such as enterprise Wi-Fi and VPNs. An access point or VPN gateway forwards an authentication request to RADIUS, which can verify the identity through Active Directory.
**Why it matters:**
It gives each user personal credentials and creates centralized access control and traceability.
**Key points to remember:**
- Typical chain: user → access point or VPN gateway → RADIUS → Active Directory.
- RADIUS can have its own user store, but AD integration avoids duplicate identity management.
**Common mistakes to avoid:**
- RADIUS is not the Wi-Fi encryption mechanism; WPA2-Enterprise protects the wireless link.
- Do not say that the access point itself validates all domain credentials.
**Oral answer (Italian):**
> RADIUS centralizza l'autenticazione per l'accesso alla rete, soprattutto per Wi-Fi aziendale e VPN. L'access point o il firewall inoltra la richiesta al server RADIUS, che può verificare l'utente tramite Active Directory. Così ogni accesso è personale e tracciabile.

### MFA

**What it is:**
MFA (Multi-Factor Authentication) combines at least two factors from different categories: something you know, something you have, and something you are. Password plus OTP is MFA; password plus PIN is not, because both belong to the knowledge category.
**Why it matters:**
A stolen password alone is insufficient to access a sensitive service, VPN, or administrator account.
**Key points to remember:**
- Knowledge: password/PIN; possession: phone, OTP token, smart card; inherence: fingerprint or face.
- State the actual combination, for example domain password plus an OTP from a registered phone.
**Common mistakes to avoid:**
- Never call password + PIN MFA, and do not limit MFA only to remote VPN access.
- Do not say merely “use MFA” without identifying the different factors.
**Oral answer (Italian):**
> L'MFA richiede almeno due fattori di categorie diverse. Per esempio, una password è qualcosa che conosco e un codice OTP sul telefono è qualcosa che possiedo. Password e PIN, invece, non sono vero MFA perché appartengono entrambi alla stessa categoria.

## 3. Security

### VPN client-to-site

**What it is:**
A client-to-site VPN creates an encrypted tunnel from a remote user's device to the company firewall acting as the VPN gateway. The firewall authenticates the user, preferably through AD/RADIUS plus MFA, terminates the tunnel, and grants controlled access to internal resources.
**Why it matters:**
Remote workers can use company services securely over an untrusted Internet connection.
**Key points to remember:**
- The laptop runs VPN client software; the perimeter firewall performs the VPN gateway role.
- The remote client may receive an internal VPN address, but ACLs should still restrict accessible resources.
**Common mistakes to avoid:**
- Do not invent a separate VPN gateway appliance when the firewall already performs that role.
- A VPN without strong authentication and authorization is an incomplete security answer.
**Oral answer (Italian):**
> Nella VPN client-to-site il dipendente remoto apre un tunnel cifrato verso il firewall aziendale, che funziona da VPN gateway. Il firewall autentica l'utente, preferibilmente con Active Directory e MFA, e permette solo l'accesso alle risorse autorizzate.

### VPN site-to-site

**What it is:**
A site-to-site VPN is a persistent encrypted tunnel between the routers or firewalls of two networks, such as headquarters and a branch. The network devices handle it transparently, so individual users do not start a VPN client.
**Why it matters:**
It securely joins geographically separate private networks across an untrusted WAN or the Internet.
**Key points to remember:**
- Both endpoints are network gateways, and routing decides which subnets cross the tunnel.
- IPsec tunnel mode commonly protects confidentiality, integrity, and endpoint authentication.
**Common mistakes to avoid:**
- Do not describe it as a remote-user connection or require each branch user to launch a client.
- Do not confuse a permanent site tunnel with ordinary Internet access between two offices.
**Oral answer (Italian):**
> La VPN site-to-site collega in modo permanente due reti, per esempio la sede centrale e una filiale. Il tunnel termina sui firewall o sui router delle due sedi ed è trasparente per gli utenti. In genere uso IPsec per cifrare e autenticare il traffico tra le sottoreti autorizzate.

### IPsec

**What it is:**
IPsec (Internet Protocol Security) is a suite of protocols operating at Layer 3. In VPN tunnel mode it protects IP traffic by providing confidentiality, integrity, and authentication; transport mode protects only the payload rather than encapsulating the complete original packet.
**Why it matters:**
It protects network-to-network or host-to-network traffic independently of a specific application.
**Key points to remember:**
- For an oral answer, focus on Layer 3 and the three properties: encryption, integrity, authentication.
- Tunnel mode is the usual reference for site-to-site VPNs.
**Common mistakes to avoid:**
- Do not confuse IPsec with TLS: IPsec protects IP traffic, while TLS protects application sessions such as HTTPS.
- Avoid unnecessary low-level protocol detail unless the commission asks for it.
**Oral answer (Italian):**
> IPsec è una suite di protocolli di livello 3 usata soprattutto nelle VPN. In modalità tunnel protegge il traffico garantendo confidenzialità, integrità e autenticazione. Non va confuso con TLS, che protegge una comunicazione applicativa come HTTPS.

### HTTPS / TLS

**What it is:**
HTTPS is HTTP protected by TLS. TLS encrypts the session and checks its integrity, while a server certificate issued by a trusted Certification Authority (CA) binds the public key to the server's identity.
**Why it matters:**
It prevents readable web traffic and helps the client detect impersonation or a Man-in-the-Middle attack.
**Key points to remember:**
- HTTPS normally uses TCP 443 and always requires a TLS certificate; redirect or block plain HTTP on port 80.
- TLS protects a web/application session, whereas a VPN can provide broader network access.
**Common mistakes to avoid:**
- Never say only “HTTPS”: mention TLS and the CA-issued certificate.
- Use TLS, not the obsolete term SSL, and do not treat HTTPS as equivalent to a VPN.
**Oral answer (Italian):**
> HTTPS è HTTP protetto da TLS. La comunicazione viene cifrata e il server presenta un certificato rilasciato da una Certification Authority, così il client può verificarne l'identità. Normalmente il servizio usa la porta 443.

### SFTP

**What it is:**
SFTP transfers and manages files through an encrypted SSH channel, normally on TCP 22. It protects both file contents and credentials; FTPS is a different secure alternative that adds TLS to FTP.
**Why it matters:**
Files often contain sensitive data, and plain FTP exposes both data and login credentials.
**Key points to remember:**
- SFTP is SSH-based and is not “FTP with an S”.
- Use SFTP or FTPS for secure transfer; state which protocol you chose.
**Common mistakes to avoid:**
- Never propose plain FTP for sensitive or company data.
- Do not confuse SFTP with FTPS or claim that SFTP normally uses FTP port 21.
**Oral answer (Italian):**
> Per trasferire file in modo sicuro uso SFTP, che opera su un canale SSH cifrato e normalmente usa la porta 22. Protegge sia i dati sia le credenziali. Non userei FTP semplice, perché trasmette le informazioni senza cifratura.

### Firma digitale

**What it is:**
A digital signature (firma digitale) is produced by hashing the document and signing that hash with the sender's private key. The recipient uses the sender's public key to verify the signature and compare hashes.
**Why it matters:**
It proves the signer's identity and detects document modification, providing authenticity and integrity.
**Key points to remember:**
- Typical explanation: SHA-256 hash → sender's private key → verification with sender's public key.
- Signing proves identity and integrity; encryption for confidentiality is a different operation.
**Common mistakes to avoid:**
- Do not use the receiver's public key to describe signing; that belongs to encryption for the receiver.
- A signature does not make the document secret, so never claim it guarantees confidentiality.
**Oral answer (Italian):**
> Nella firma digitale calcolo l'hash del documento e lo firmo con la chiave privata del mittente. Il destinatario usa la chiave pubblica del mittente per verificare la firma. In questo modo dimostro identità e integrità, ma non la riservatezza del contenuto.

### WPA2-Enterprise

**What it is:**
WPA2-Enterprise secures company Wi-Fi with individual authentication through 802.1X and a RADIUS server, often integrated with Active Directory. The access point relays the exchange; wireless clients should be placed in dedicated VLANs with appropriate ACLs.
**Why it matters:**
Unlike one shared password, individual identities can be revoked, audited, and assigned specific permissions.
**Key points to remember:**
- Authentication path: user → AP → RADIUS → AD; guests belong on an Internet-only guest VLAN.
- MDM may enforce mobile-device policy, while a WLC centrally manages multiple access points.
**Common mistakes to avoid:**
- Never propose WPA2-Personal or obsolete WEP for company Wi-Fi.
- Do not put wireless clients in the server VLAN or say that RADIUS provides radio encryption.
**Oral answer (Italian):**
> In azienda uso WPA2-Enterprise, non una password condivisa. Ogni utente si autentica tramite RADIUS, che può essere integrato con Active Directory. Inoltre separo i dispositivi wireless in una VLAN dedicata e limito l'accesso con ACL.

### Attacks and countermeasures

**What it is:**
Sniffing passively captures traffic; a MITM intercepts and may alter it; replay resends a previously valid authentication message; credential theft obtains passwords through phishing, malware, brute force, or a breach. Each attack requires a matching control rather than one generic solution.
**Why it matters:**
Naming the attack mechanism explains why a particular countermeasure is effective.
**Key points to remember:**
- Sniffing → TLS, IPsec/VPN, SFTP; MITM → validated certificates and TLS; replay → expiring timestamped tickets or OTPs.
- Credential theft → MFA, GPO password policy, rate limiting, and password-safe authentication such as Kerberos.
**Common mistakes to avoid:**
- Do not list attacks without pairing each one with a specific countermeasure.
- “Use a firewall” alone does not stop every attack; Kerberos particularly helps against replay through timestamps and expiry.
**Oral answer (Italian):**
> Associo ogni attacco alla sua contromisura. Contro lo sniffing cifro il traffico; contro il MITM verifico i certificati TLS. Per il replay uso ticket o codici temporanei, mentre contro il furto di credenziali applico MFA e policy centralizzate.

## 4. Fault tolerance and continuity

### RAID

**What it is:**
RAID combines disks for availability after hardware failure. RAID 1 mirrors data across two disks; RAID 5 uses distributed parity across at least three disks and tolerates one failure; RAID 6 uses dual distributed parity across at least four disks and tolerates two.
**Why it matters:**
A server can continue operating while a failed disk is replaced and the array is rebuilt.
**Key points to remember:**
- Choose and name the RAID level according to the required fault tolerance and capacity trade-off.
- RAID protects availability after disk failure; backups protect recoverability after data loss.
**Common mistakes to avoid:**
- RAID is not backup and does not protect against deletion, ransomware, corruption, or building loss.
- RAID 5 parity is distributed, not stored on one dedicated parity disk.
**Oral answer (Italian):**
> Il RAID aumenta la tolleranza ai guasti dei dischi. RAID 1 usa il mirroring, RAID 5 tollera un disco guasto e RAID 6 ne tollera due. Però il RAID non è un backup: mantiene disponibile il sistema, ma non recupera dati cancellati o cifrati da un ransomware.

### Backup

**What it is:**
A backup is a recoverable copy stored separately from production data. A full backup copies everything; an incremental copies changes since the latest backup of any type; a differential copies changes since the latest full backup.
**Why it matters:**
It enables recovery from deletion, corruption, ransomware, hardware loss, or a physical disaster.
**Key points to remember:**
- A practical schedule is weekly full plus daily incremental, with restore tests and retention rules.
- Keep a fast local copy on a NAS and an offsite or cloud copy for site-wide disasters.
**Common mistakes to avoid:**
- Do not say merely “we make backups”: state type, frequency, destination, and verification.
- Never rely only on a local copy or present RAID as the backup strategy.
**Oral answer (Italian):**
> Una politica semplice può prevedere un backup completo settimanale e incrementali giornalieri. Mantengo una copia locale sul NAS per il ripristino rapido e una copia off-site o cloud per i disastri fisici. Verifico anche periodicamente che il restore funzioni.

### NAS vs SAN

**What it is:**
A NAS (Network Attached Storage) offers file-level storage over the ordinary network and suits sharing and local backups. A SAN (Storage Area Network) offers block-level storage over a dedicated high-performance storage network, often through Fibre Channel or iSCSI.
**Why it matters:**
The choice balances simplicity and cost against the performance and availability required by large databases and critical applications.
**Key points to remember:**
- NAS: file level, normal LAN, simpler and cheaper. SAN: block level, dedicated infrastructure, faster and more complex.
- A NAS is usually sufficient for a small or medium organization; a heavy database may justify a SAN.
**Common mistakes to avoid:**
- Do not use NAS and SAN as interchangeable names for centralized storage.
- Do not propose a SAN automatically when the workload does not justify its cost and complexity.
**Oral answer (Italian):**
> Un NAS offre file condivisi sulla normale rete ed è adatto anche ai backup locali. Una SAN, invece, fornisce storage a blocchi su un'infrastruttura dedicata e offre prestazioni maggiori. La SAN ha senso soprattutto per database grandi o servizi critici.

### Disaster recovery

**What it is:**
Disaster Recovery (DR) is the plan, procedures, people, and target infrastructure needed to restore operations after a major event. RPO is the maximum acceptable data loss measured in time; RTO is the maximum acceptable time before the service is operational again.
**Why it matters:**
A backup file alone does not define how the organization will recover systems, dependencies, and service continuity.
**Key points to remember:**
- RPO asks “how far back can the data go?”; RTO asks “how long can the service remain unavailable?”
- Restore recovers data; recovery includes restore, configuration, service restart, and verification at another viable location if necessary.
**Common mistakes to avoid:**
- Never mention DR without RPO and RTO or confuse backup with the complete recovery plan.
- A copy in the same building is not sufficient protection against a site-wide disaster.
**Oral answer (Italian):**
> Il Disaster Recovery è il piano completo per ripristinare i servizi dopo un evento grave. L'RPO indica quanti dati posso perdere in termini di tempo, mentre l'RTO indica entro quanto il servizio deve tornare operativo. Il backup è solo una parte di questo piano.

### Dual ISP

**What it is:**
Dual ISP means using two WAN connections from different Internet providers. The edge firewall or router can fail over automatically to the secondary line, or in some designs load-balance traffic across both.
**Why it matters:**
It reduces downtime caused by a failed access circuit or a provider-specific outage.
**Key points to remember:**
- Different providers reduce correlated failure risk; health checks trigger automatic failover.
- Failover switches to a standby path, while load balancing uses multiple paths concurrently.
**Common mistakes to avoid:**
- Do not say only “two connections”; specify different ISPs and failover or load balancing.
- Dual ISP does not help if both circuits share the same physical path or failed dependency.
**Oral answer (Italian):**
> Per rendere più affidabile l'accesso a Internet uso due collegamenti con ISP diversi. Il firewall controlla la linea principale e, se non è disponibile, passa automaticamente alla secondaria. Questo è failover; il load balancing, invece, usa più linee nello stesso momento.

### High Availability

**What it is:**
High Availability (HA) uses redundant components and automated failover to keep a service running after a component failure. An active/standby pair has one active server or firewall and one synchronized standby ready to assume its role.
**Why it matters:**
It reduces interruption without requiring manual replacement before the service can resume.
**Key points to remember:**
- HA may apply to firewalls, servers, switches, and application instances; state and configuration must be synchronized where required.
- HA addresses local component failure, while DR addresses major loss of a site or environment.
**Common mistakes to avoid:**
- Do not call two unsynchronized devices an HA pair or assume redundancy alone guarantees automatic failover.
- Do not confuse load balancing, HA, backup, and disaster recovery; they solve related but different problems.
**Oral answer (Italian):**
> L'alta disponibilità usa componenti ridondanti per ridurre l'interruzione del servizio. In una coppia active/standby, il dispositivo di riserva è sincronizzato e subentra se quello attivo si guasta. L'HA gestisce guasti locali; il Disaster Recovery riguarda eventi più estesi.

### UPS

**What it is:**
A UPS (gruppo di continuità) supplies short-term battery power and conditions the electrical supply when mains power fails or becomes unstable. It can trigger an orderly server shutdown or bridge the interval before a generator starts.
**Why it matters:**
It prevents abrupt shutdowns, data corruption, and immediate loss of critical network and server services.
**Key points to remember:**
- Protect servers, storage, core networking, and firewalls; monitor battery condition and runtime.
- A UPS supports short outages and safe shutdown, while a generator supports longer interruptions.
**Common mistakes to avoid:**
- Do not describe a UPS as unlimited backup power or omit maintenance and capacity planning.
- A UPS protects electrical continuity, not data recovery; backups are still required.
**Oral answer (Italian):**
> L'UPS mantiene alimentati per un tempo limitato server e apparati di rete durante un blackout. Permette di superare una breve interruzione oppure di spegnere i sistemi in modo controllato. Non sostituisce né un generatore per guasti lunghi né il backup dei dati.

## 5. Bridge to Informatica

### Protecting a database through network infrastructure

**What it is:**
Informatica explains how a DBMS stores, structures, queries, and controls data; Sistemi e Reti explains the infrastructure that transports that data and limits who can reach the DBMS. Network protection combines internal placement, segmentation, ACLs, encrypted protocols, identity controls, monitoring, redundancy, and recovery.
**Why it matters:**
Database permissions are necessary but insufficient if the database is directly exposed or its traffic and host infrastructure are poorly protected.
**Key points to remember:**
- Keep the DB in an internal server subnet, never in the DMZ; permit only required application → DB ports through the firewall.
- Protect data in transit with TLS, VPN/IPsec, or SFTP; use MFA and least privilege, then RAID/HA for availability and tested offsite backups for recovery.
**Common mistakes to avoid:**
- Do not claim that encryption, firewalling, RAID, or backup alone provides complete data protection.
- Keep confidentiality, integrity, authentication, availability, and recovery as distinct requirements.
**Oral answer (Italian):**
> L'Informatica studia come il database organizza e gestisce i dati; Sistemi e Reti protegge l'infrastruttura che li trasporta e rende disponibile il DBMS. Per esempio, tengo il database nella rete interna, filtro gli accessi con il firewall, cifro i dati in transito e preparo ridondanza e backup per la continuità.

**Ready bridge sentence (Italian):**
> Questo argomento collega Sistemi e Reti all'Informatica: il database conserva e gestisce i dati, mentre la rete controlla come questi dati vengono trasmessi, protetti e resi disponibili.

**Worked context: the 2024 regional healthcare simulation**

The simulation connected about 2,000 private healthcare facilities to a regional data center, assigning each facility an isolated `/28` subnet from `10.100.0.0/16`. ACLs allowed each site to reach only the data center, while site-to-site IPsec VPNs and SFTP or HTTPS protected sensitive health data in transit. The data center combined restricted access, encrypted storage, RAID 6, logging, offsite backups, and defined RPO/RTO values. It is a useful example of subnetting, routing, security, and continuity working together rather than as isolated technologies.

## 6. Likely oral questions

**Q: Che cos'è una VLAN e perché si usa?**
A: Logical Layer 2 segmentation; one subnet per VLAN; security and broadcast separation; Layer 3 device for inter-VLAN routing.
**Q: Qual è la relazione tra VLAN, subnet e trunk 802.1Q?**
A: VLAN is Layer 2, subnet is Layer 3; a trunk carries several VLANs with tags; a Layer 3 switch routes between their subnets.
**Q: Perché il web server va nella DMZ e il database no?**
A: The web server must be public; the DB stays internal; the firewall permits only the web-to-DB service port.
**Q: Come descriveresti una regola ACL corretta?**
A: State direction, protocol, source, destination, and port; give an example such as Internet → DMZ TCP 443; default-deny unnecessary traffic.
**Q: Da quali componenti è formato Active Directory?**
A: LDAP for directory operations, Kerberos for authentication/SSO, DNS for service discovery, and GPO for centralized policy.
**Q: Come funziona Kerberos senza inviare password sulla rete?**
A: Initial authentication produces time-limited tickets; services accept tickets; DNS locates the DC and timestamps reduce replay.
**Q: Qual è la differenza tra VPN client-to-site e site-to-site?**
A: Remote device → company firewall with user authentication versus permanent gateway → gateway tunnel joining two networks.
**Q: Come proteggeresti i dati durante la trasmissione?**
A: Select the layer: HTTPS/TLS for web, SFTP for files, IPsec VPN for network tunnels; validate certificates and authenticate endpoints.
**Q: Perché password e PIN non costituiscono MFA?**
A: Both are knowledge factors; combine different categories, such as password plus possession of an OTP device.
**Q: Qual è la differenza tra RAID e backup?**
A: RAID keeps service available after disk failure; backup restores data after deletion, corruption, ransomware, or site loss.
**Q: Che differenza c'è tra RPO e RTO?**
A: RPO is acceptable data loss measured in time; RTO is acceptable service downtime before recovery.
**Q: Un'azienda ha dipendenti da remoto: cosa configuri?**
A: Client-to-site VPN on the firewall gateway, IPsec or another secure tunnel, AD/RADIUS authentication, MFA, and restrictive ACLs.
**Q: Dal punto di vista della rete, come proteggi un database?**
A: Internal server subnet, no direct Internet route, least-privilege firewall rules, TLS, identity controls, monitoring, HA, and tested backups.
**Q: Puoi fare un esempio in cui più tecnologie lavorano insieme?**
A: Use the healthcare simulation: isolated `/28` site networks, ACLs, site-to-site IPsec, secure transfer, RAID 6, offsite backup, RPO/RTO.

## 7. Study priority

### Must know

- Explain VLAN + subnet + 802.1Q + inter-VLAN routing as one connected concept.
- Explain DMZ, directional firewall/ACL rules, NAT, DNS, and DHCP without vague phrases.
- Say Active Directory with LDAP, Kerberos, DNS, GPO; explain DC redundancy, SSO, RADIUS, and real MFA.
- Compare client-to-site and site-to-site VPNs; distinguish IPsec, TLS/HTTPS, and SFTP.
- Explain RAID versus backup and define RPO/RTO accurately.
- Practise the Italian oral blocks aloud: precision is already strong, so delivery and concise phrasing are the priority.

### Should know

- Digital signature: hash + sender's private key; authenticity and integrity, not confidentiality.
- WPA2-Enterprise with RADIUS/AD, dedicated wireless VLANs, and guest isolation.
- Match sniffing, MITM, replay, and credential theft to specific controls.
- Compare NAS and SAN; explain dual ISP, active/standby HA, UPS, and how these differ from DR.
- Use the 2024 healthcare simulation as a short example of integrated security and continuity.

### Only if asked

- Detailed subnet arithmetic beyond the formula and the familiar `/24` to `/30` masks.
- Native VLAN behavior, the complete Kerberos ticket exchange, IPsec transport mode, or low-level RAID calculations.
- WLC, MDM, FTPS, Fibre Channel/iSCSI, and load-balancer implementation details.

---

## Sources

- `materials/sri/cheat-sheet.md`
- `materials/sri/concept-rescue.md`
- `materials/sri/simulation-2024.md`
- `materials/sri/templates.md`
