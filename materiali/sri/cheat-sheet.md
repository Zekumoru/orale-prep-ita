# Cheat Sheet — Maturità Sistemi e Reti

Rivedi questo foglio domani mattina prima della prova. 15-20 minuti.

---

## 1. Struttura della risposta (seguila sempre)

1. Analisi scenario
2. Infrastruttura di rete / schema topologico
3. Piano di indirizzamento
4. Hardware necessario
5. Software e servizi
6. Sicurezza
7. Autenticazione / privacy
8. Attacchi e contromisure
9. Tolleranza ai guasti / continuità operativa
10. Cloud (se richiesto)

---

## 2. Scenario → Tecnologie (mappatura rapida)

| Lo scenario dice... | Tu scrivi... |
|---|---|
| Sito web pubblico | DMZ, firewall ACL (porta 443), web server (Apache/Nginx su Linux), HTTPS + certificato TLS, database INTERNO (non in DMZ), DNS |
| Reparti / dipartimenti | VLAN + subnet per ciascuno, switch L3, ACL tra VLAN, DHCP |
| Dipendenti remoti / smart working | VPN client-to-site (IPsec), firewall come VPN gateway, MFA, AD |
| Sede distaccata | VPN site-to-site (IPsec), router su entrambi i lati, doppio ISP se critico |
| Tablet / smartphone / Wi-Fi | WPA2-Enterprise, RADIUS → AD, MDM, VLAN dedicata wireless, WLC se multi-AP |
| Ospiti / visitatori | VLAN guest separata, solo accesso Internet, nessun accesso alla LAN |
| Gestione utenti centralizzata | Active Directory, Domain Controller (almeno 2), LDAP + Kerberos + DNS |
| Dati sensibili | Cifratura (AES-256), VPN, SFTP, certificati, logging, GDPR |
| Alta disponibilità | Server/firewall in HA, RAID 5/6, dual ISP, UPS, NAS, backup locale + cloud |
| Servizi pubblici italiani | SPID (livello 2), CIE, CNS per autenticazione MFA |

---

## 3. Definizioni chiave (in italiano)

**DMZ:** Zona demilitarizzata, rete separata dalla LAN interna dove si collocano i servizi accessibili da Internet (web server). Il firewall filtra il traffico tra Internet, DMZ e LAN.

**VLAN:** Segmentazione logica della rete a livello 2. Ogni VLAN ha la propria sottorete IP. La comunicazione tra VLAN richiede uno switch L3 con ACL.

**ACL:** Access Control List, regole sul firewall o switch L3 che consentono o bloccano il traffico in base a IP sorgente, IP destinazione e porta.

**NAT:** Network Address Translation, traduce indirizzi IP privati in pubblici per l'accesso a Internet.

**Active Directory:** Servizio di directory Microsoft per la gestione centralizzata di utenti, gruppi e risorse. Usa LDAP (gestione), Kerberos (autenticazione/SSO), DNS (localizzazione Domain Controller).

**Kerberos/SSO:** L'utente si autentica una volta, riceve un ticket temporaneo, accede a tutte le risorse senza reinserire le credenziali. Le password non viaggiano in rete.

**VPN client-to-site:** Tunnel cifrato (IPsec) tra il dispositivo di un utente remoto e il firewall aziendale (VPN gateway). L'utente ottiene un IP interno.

**VPN site-to-site:** Tunnel cifrato permanente tra i router/firewall di due sedi. Sempre attivo, trasparente per gli utenti.

**WPA2-Enterprise:** Wi-Fi con autenticazione individuale via RADIUS (→ AD). Mai WPA2-Personal in azienda.

**RADIUS:** Server di autenticazione centralizzata per Wi-Fi, VPN, accesso rete. Si integra con AD.

**MFA:** Autenticazione a più fattori. Qualcosa che conosci (password) + qualcosa che possiedi (OTP/smartphone) + qualcosa che sei (biometria). Servono almeno 2 categorie diverse.

**RAID 5:** Dati + parità distribuita su 3+ dischi. Tollera 1 guasto. RAID NON è backup.

**NAS:** Storage di rete per file sharing e backup locale. SAN = rete storage dedicata per database.

**Disaster Recovery:** Piano di ripristino dopo evento catastrofico. RPO = massima perdita dati accettabile. RTO = tempo massimo di ripristino.

**Firma digitale:** Hash del documento cifrato con la chiave privata del mittente. Prova identità + integrità.

**IPsec:** Suite di protocolli per cifratura VPN a livello 3. Garantisce confidenzialità, integrità, autenticazione.

---

## 4. Frasi pronte (copia e adatta)

### DMZ
> I servizi accessibili da Internet vengono collocati in una DMZ separata dalla LAN interna. Il traffico viene filtrato dal firewall tramite ACL, consentendo solo le porte necessarie (HTTPS porta 443). Anche in caso di compromissione del server pubblico, l'attaccante non avrebbe accesso ai server interni.

### VLAN + Subnet
> La rete locale viene segmentata in VLAN distinte per ciascun reparto. Ad ogni VLAN viene assegnata una sottorete IP dedicata (es. VLAN 10 — Amministrazione — 192.168.10.0/24). La comunicazione tra VLAN è gestita da uno switch L3 con ACL.

### Active Directory
> Per la gestione centralizzata degli utenti si adotta Windows Server con Active Directory. LDAP gestisce utenti e gruppi, Kerberos garantisce autenticazione sicura e SSO, le GPO applicano criteri di sicurezza uniformi su tutti i dispositivi del dominio.

### VPN client-to-site
> I dipendenti remoti accedono alla rete aziendale tramite VPN client-to-site. Il firewall ASA funge da VPN gateway, autenticando gli utenti tramite AD e stabilendo un tunnel cifrato con IPsec. L'accesso richiede MFA.

### Wi-Fi / RADIUS / MDM
> La rete wireless utilizza WPA2-Enterprise con autenticazione tramite server RADIUS integrato con AD. I dispositivi mobili sono gestiti tramite MDM. Il traffico wireless è isolato su una VLAN dedicata con ACL.

### Backup
> Si prevede backup completo settimanale e incrementale giornaliero. I dati vengono salvati su NAS locale e replicati su cloud per protezione da disastri fisici.

### Tolleranza ai guasti
> L'infrastruttura prevede ridondanza: server e firewall in HA (active/standby), dischi in RAID 5, UPS, doppia connettività Internet con due ISP (failover). Il piano di disaster recovery prevede RPO di 24 ore e RTO di 4 ore.

### Attacchi e contromisure
> Sniffing e MITM: cifratura TLS/HTTPS e VPN. Certificati digitali per prevenire MITM. Kerberos con ticket temporanei previene replay. Furto credenziali: MFA, GPO password complesse, cifratura credenziali.

### HTTPS / TLS
> Il traffico web è protetto tramite HTTPS con certificato TLS rilasciato da una CA, garantendo cifratura e autenticità del server.

### DNS
> DNS interno per la risoluzione dei nomi nel dominio AD e localizzazione dei Domain Controller. DNS esterno gestito dal provider per il dominio pubblico.

---

## 5. Subnetting — riferimento rapido

**Formula:** host utilizzabili = 2^(bit host) - 2

**Salto tra sottoreti:** 256 - ultimo ottetto della maschera

| CIDR | Maschera | Host | Salto |
|---|---|---|---|
| /24 | 255.255.255.0 | 254 | 256 |
| /25 | 255.255.255.128 | 126 | 128 |
| /26 | 255.255.255.192 | 62 | 64 |
| /27 | 255.255.255.224 | 30 | 32 |
| /28 | 255.255.255.240 | 14 | 16 |
| /29 | 255.255.255.248 | 6 | 8 |
| /30 | 255.255.255.252 | 2 | 4 |

**Wildcard mask** = 255.255.255.255 - subnet mask (usata nelle ACL)

**IP privati:** Classe A = 10.0.0.0/8, Classe B = 172.16.0.0/12, Classe C = 192.168.0.0/16

**Regola esame:** server = IP statico, client = DHCP. Gateway = .1 della sottorete.

---

## 6. Porte da ricordare

| Servizio | Porta |
|---|---|
| HTTP | 80 |
| HTTPS | 443 |
| SSH / SFTP | 22 |
| FTP | 21 |
| DNS | 53 |
| DHCP | 67/68 |
| MySQL | 3306 |
| PostgreSQL | 5432 |
| SMTP | 25 / 587 |

---

## 7. Errori da NON fare

- **Mai dire solo "si usa un firewall"** → specifica DOVE, COSA filtra, QUALI porte
- **Mai dire solo "HTTPS"** → aggiungi "con certificato TLS rilasciato da una CA"
- **Mai confondere HTTPS con VPN** → HTTPS cifra traffico web, VPN dà accesso alla rete interna
- **Mai mettere il database nella DMZ** → il DB è INTERNO, il web server nella DMZ ci comunica tramite il firewall
- **Mai dire solo "Active Directory"** → menziona LDAP, Kerberos, DNS
- **Mai dire VLANs senza subnet** → ogni VLAN = una sottorete
- **Mai dire "backup" senza specificare** → tipo (completo/incrementale), frequenza (settimanale/giornaliero), dove (locale + cloud)
- **Mai dire RAID = backup** → RAID protegge da guasto disco, backup protegge da perdita dati
- **Mai dire "disaster recovery" senza RPO e RTO**
- **Mai dire WPA2-Personal in azienda** → sempre WPA2-Enterprise con RADIUS
- **Mai dire password + PIN = MFA** → servono fattori di CATEGORIE diverse
- **Mai dire solo "si usa FTP"** → sempre SFTP (cifrato)
- **Mai dire solo "si fa il backup"** → specifica locale + cloud/offsite

---

## 8. Regole ACL — direzione del traffico

Quando descrivi le ACL, specifica sempre la direzione:

- **Internet → DMZ:** solo porte specifiche (es. 443)
- **Internet → LAN:** BLOCCATO
- **DMZ → LAN:** solo traffico necessario (es. web server → database su porta 3306)
- **LAN → DMZ:** consentito per gestione
- **LAN → Internet:** consentito con NAT

---

## 9. Hardware tipico da elencare

- Router di frontiera (collegamento ISP)
- Firewall ASA (gestione zone: Internet, DMZ, LAN)
- Switch L3 (routing inter-VLAN, ACL)
- Switch L2 (connessione dispositivi)
- Access Point (+ WLC se multi-AP)
- Server: Domain Controller x2, web server, DB server, DNS, DHCP, RADIUS
- NAS (storage + backup locale)
- UPS
- Cablaggio: fibra ottica (backbone), UTP Cat.6 (dispositivi terminali)

---

## 10. Software/servizi tipici da elencare

- Windows Server + Active Directory + DNS + DHCP
- Linux + Apache/Nginx (web server)
- MySQL/PostgreSQL (database)
- Server RADIUS
- Software di backup
- Software di monitoraggio (SNMP)
- MDM (se dispositivi mobili)
- Antivirus/antimalware

---

In bocca al lupo!
