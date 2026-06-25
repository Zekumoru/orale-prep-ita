# MySQL — Argomenti pratici

> Questa guida usa conoscenza standard di MySQL; questi argomenti non sono sviluppati nelle slide Baralis sulla progettazione di database. Gli esempi sono per MySQL 8.x e usano InnoDB dove servono le transazioni.

## Trigger

### Quale problema risolve

Alcune regole o effetti collaterali devono verificarsi per ogni modifica, indipendentemente da quale applicazione o utente abbia eseguito l'SQL. Una query normale viene eseguita solo quando un chiamante la invia esplicitamente; un trigger attacca validazione, aggiornamenti derivati o auditing direttamente a un evento sulla tabella.

### Perché esiste

Le istruzioni SQL di base non eseguono automaticamente logica correlata. I trigger colmano questa lacuna reagendo alle modifiche delle righe dentro il database, centralizzando comportamenti che non devono dipendere dal fatto che ogni applicazione ricordi un'istruzione aggiuntiva.

### Cos'è

Un trigger MySQL è un oggetto del database associato a una tabella che viene eseguito automaticamente **per ogni riga interessata** a un tempo specificato (`BEFORE` o `AFTER`) e un evento (`INSERT`, `UPDATE` o `DELETE`).

Riferimenti di transizione per evento:

- `INSERT`: `NEW.colonna` è disponibile; `OLD` no.
- `UPDATE`: sia `OLD.colonna` che `NEW.colonna` sono disponibili.
- `DELETE`: `OLD.colonna` è disponibile; `NEW` no.
- In un trigger `BEFORE INSERT` o `BEFORE UPDATE`, `SET NEW.colonna = ...` può normalizzare o derivare il valore in arrivo. `OLD` è in sola lettura, e `NEW` non può essere modificato in un trigger `AFTER`.
- `BEFORE` è appropriato per validazione o modifica prima del salvataggio. `AFTER` è appropriato quando la modifica deve essere già avvenuta, come scrivere una riga di audit.

### Sintassi

```sql
DELIMITER //

CREATE TRIGGER nome_trigger
BEFORE INSERT ON nome_tabella
FOR EACH ROW
BEGIN
    -- Validare o modificare NEW.colonna qui.
END//

CREATE TRIGGER altro_trigger
AFTER UPDATE ON nome_tabella
FOR EACH ROW
BEGIN
    -- Leggere OLD.colonna e NEW.colonna qui.
END//

DELIMITER ;

DROP TRIGGER IF EXISTS nome_trigger;
```

### Esempio con codice

Questo esempio valida i dati dei conti prima delle scritture e registra inserimenti, modifiche di saldo e cancellazioni in una tabella di audit immutabile.

```sql
DROP DATABASE IF EXISTS oral_trigger_demo;
CREATE DATABASE oral_trigger_demo;
USE oral_trigger_demo;

CREATE TABLE conto (
    id_conto BIGINT PRIMARY KEY AUTO_INCREMENT,
    intestatario VARCHAR(100) NOT NULL,
    saldo DECIMAL(12,2) NOT NULL DEFAULT 0.00
) ENGINE = InnoDB;

CREATE TABLE conto_audit (
    id_audit BIGINT PRIMARY KEY AUTO_INCREMENT,
    id_conto BIGINT NOT NULL,
    tipo_operazione ENUM('INSERT', 'UPDATE', 'DELETE') NOT NULL,
    vecchio_saldo DECIMAL(12,2) NULL,
    nuovo_saldo DECIMAL(12,2) NULL,
    data_modifica TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    modificato_da VARCHAR(288) NOT NULL
) ENGINE = InnoDB;

DELIMITER //

CREATE TRIGGER conto_bi_validazione
BEFORE INSERT ON conto
FOR EACH ROW
BEGIN
    SET NEW.intestatario = TRIM(NEW.intestatario);
    IF NEW.intestatario = '' THEN
        SIGNAL SQLSTATE '45000'
            SET MESSAGE_TEXT = 'Il nome dell intestatario non può essere vuoto';
    END IF;
    IF NEW.saldo < 0 THEN
        SIGNAL SQLSTATE '45000'
            SET MESSAGE_TEXT = 'Il saldo iniziale non può essere negativo';
    END IF;
END//

CREATE TRIGGER conto_bu_validazione
BEFORE UPDATE ON conto
FOR EACH ROW
BEGIN
    IF NEW.saldo < 0 THEN
        SIGNAL SQLSTATE '45000'
            SET MESSAGE_TEXT = 'Il saldo non può essere negativo';
    END IF;
END//

CREATE TRIGGER conto_ai_audit
AFTER INSERT ON conto
FOR EACH ROW
BEGIN
    INSERT INTO conto_audit
        (id_conto, tipo_operazione, vecchio_saldo, nuovo_saldo, modificato_da)
    VALUES
        (NEW.id_conto, 'INSERT', NULL, NEW.saldo, CURRENT_USER());
END//

CREATE TRIGGER conto_au_audit
AFTER UPDATE ON conto
FOR EACH ROW
BEGIN
    IF NOT (OLD.saldo <=> NEW.saldo) THEN
        INSERT INTO conto_audit
            (id_conto, tipo_operazione, vecchio_saldo, nuovo_saldo, modificato_da)
        VALUES
            (NEW.id_conto, 'UPDATE', OLD.saldo, NEW.saldo, CURRENT_USER());
    END IF;
END//

CREATE TRIGGER conto_ad_audit
AFTER DELETE ON conto
FOR EACH ROW
BEGIN
    INSERT INTO conto_audit
        (id_conto, tipo_operazione, vecchio_saldo, nuovo_saldo, modificato_da)
    VALUES
        (OLD.id_conto, 'DELETE', OLD.saldo, NULL, CURRENT_USER());
END//

DELIMITER ;

INSERT INTO conto (intestatario, saldo)
VALUES ('  Mario Rossi  ', 1000.00);

UPDATE conto
SET saldo = saldo + 250.00
WHERE id_conto = 1;

DELETE FROM conto
WHERE id_conto = 1;

SELECT * FROM conto_audit ORDER BY id_audit;
```

### Quando usarlo

Usare i trigger per invarianti compatti e cross-applicazione, storico di audit, normalizzazione dei valori in arrivo, o mantenimento di un piccolo valore derivato quando il database deve garantire il comportamento per ogni scrittore.

### Quando NON usarlo

Non nascondere grandi flussi di lavoro nei trigger: la loro esecuzione implicita rende più difficile debug, ordinamento e comprensione delle prestazioni. Preferire i vincoli dichiarativi (`CHECK`, `NOT NULL`, `UNIQUE`, chiavi esterne) per le regole che possono esprimere.

**Risposta orale:**

> "Un trigger è un oggetto della base di dati associato a una tabella, che viene eseguito automaticamente per ogni riga interessata da un evento INSERT, UPDATE o DELETE. Un trigger BEFORE viene eseguito prima della modifica ed è utile per validare o modificare i valori NEW; un trigger AFTER viene eseguito dopo una modifica riuscita, per esempio per registrare un audit. In INSERT esiste NEW, in DELETE esiste OLD, mentre in UPDATE sono disponibili entrambi."

## Stored Procedure

### Quale problema risolve

Un'operazione di business spesso richiede più istruzioni, validazione, parametri, gestione transazionale e risultati multipli. Ripetere questa sequenza in ogni client crea comportamenti inconsistenti e round trip di rete aggiuntivi.

### Perché esiste

Le query ordinarie esprimono singole operazioni sui dati. Una stored procedure impacchetta un flusso di lavoro riutilizzabile e orientato ai comandi nel server del database e espone un'interfaccia di chiamata controllata.

### Cos'è

Una stored procedure è una routine nominata memorizzata nel database e invocata esplicitamente con `CALL`. Può eseguire più istruzioni SQL, usare flussi di controllo e transazioni, restituire result set e scambiare valori attraverso parametri:

- `IN`: valore fornito dal chiamante; è la modalità predefinita.
- `OUT`: valore assegnato dalla procedura e restituito al chiamante.
- `INOUT`: valore iniziale fornito dal chiamante e valore eventualmente modificato restituito.

A differenza di una funzione, una procedura non si usa come espressione scalare dentro `SELECT` e non è tenuta a restituire esattamente un valore.

### Sintassi

`DELIMITER` è un comando del client MySQL, non un'istruzione SQL lato server. Impedisce temporaneamente al client di trattare i punti e virgola dentro il corpo della routine come fine del `CREATE PROCEDURE`.

```sql
DELIMITER //

CREATE PROCEDURE nome_procedura(
    IN p_input INT,
    OUT p_output DECIMAL(12,2),
    INOUT p_contatore INT
)
BEGIN
    DECLARE v_locale INT DEFAULT 0;
    -- Istruzioni SQL e flusso di controllo
    SET p_output = 0.00;
    SET p_contatore = p_contatore + 1;
END//

DELIMITER ;

SET @risultato = NULL;
SET @contatore = 0;
CALL nome_procedura(10, @risultato, @contatore);
SELECT @risultato, @contatore;
```

### Esempio con codice

La procedura registra un movimento di magazzino e aggiorna l'inventario atomicamente.

```sql
DROP DATABASE IF EXISTS oral_procedure_demo;
CREATE DATABASE oral_procedure_demo;
USE oral_procedure_demo;

CREATE TABLE prodotto (
    id_prodotto BIGINT PRIMARY KEY,
    nome_prodotto VARCHAR(100) NOT NULL,
    unita_disponibili INT NOT NULL,
    CONSTRAINT chk_stock_non_negativo CHECK (unita_disponibili >= 0)
) ENGINE = InnoDB;

CREATE TABLE movimento_magazzino (
    id_movimento BIGINT PRIMARY KEY AUTO_INCREMENT,
    id_prodotto BIGINT NOT NULL,
    variazione_quantita INT NOT NULL,
    motivo VARCHAR(100) NOT NULL,
    data_creazione TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    CONSTRAINT fk_movimento_prodotto
        FOREIGN KEY (id_prodotto) REFERENCES prodotto(id_prodotto)
) ENGINE = InnoDB;

INSERT INTO prodotto (id_prodotto, nome_prodotto, unita_disponibili)
VALUES (1, 'Adattatore USB-C', 20);

DELIMITER //

CREATE PROCEDURE registra_vendita(
    IN p_id_prodotto BIGINT,
    IN p_quantita INT,
    OUT p_stock_rimanente INT,
    INOUT p_contatore_operazioni INT
)
BEGIN
    DECLARE v_stock_corrente INT;

    DECLARE EXIT HANDLER FOR SQLEXCEPTION
    BEGIN
        ROLLBACK;
        RESIGNAL;
    END;

    IF p_quantita <= 0 THEN
        SIGNAL SQLSTATE '45000'
            SET MESSAGE_TEXT = 'La quantità di vendita deve essere positiva';
    END IF;

    START TRANSACTION;

    IF NOT EXISTS (
        SELECT 1 FROM prodotto WHERE id_prodotto = p_id_prodotto
    ) THEN
        SIGNAL SQLSTATE '45000'
            SET MESSAGE_TEXT = 'Prodotto sconosciuto';
    END IF;

    SELECT unita_disponibili
    INTO v_stock_corrente
    FROM prodotto
    WHERE id_prodotto = p_id_prodotto
    FOR UPDATE;

    IF v_stock_corrente < p_quantita THEN
        SIGNAL SQLSTATE '45000'
            SET MESSAGE_TEXT = 'Stock insufficiente';
    END IF;

    UPDATE prodotto
    SET unita_disponibili = unita_disponibili - p_quantita
    WHERE id_prodotto = p_id_prodotto;

    INSERT INTO movimento_magazzino (id_prodotto, variazione_quantita, motivo)
    VALUES (p_id_prodotto, -p_quantita, 'VENDITA');

    SELECT unita_disponibili
    INTO p_stock_rimanente
    FROM prodotto
    WHERE id_prodotto = p_id_prodotto;

    SET p_contatore_operazioni = p_contatore_operazioni + 1;
    COMMIT;
END//

DELIMITER ;

SET @rimanente = NULL;
SET @operazioni = 0;
CALL registra_vendita(1, 3, @rimanente, @operazioni);
SELECT @rimanente AS stock_rimanente,
       @operazioni AS operazioni_eseguite;
SELECT * FROM movimento_magazzino;
```

### Quando usarla

Usare una procedura per operazioni stabili multi-istruzione condivise da più client, validazione lato server accoppiata alle scritture, operazioni amministrative controllate e lavori batch.

### Quando NON usarla

Non creare una procedura per una singola query semplice né spostare logica di dominio che cambia rapidamente nel database senza un piano di deployment/versioning.

**Risposta orale:**

> "Una stored procedure è una routine memorizzata nel DBMS e richiamata esplicitamente con CALL. Può contenere più istruzioni SQL, controlli, transazioni e parametri: IN per i valori in ingresso, OUT per quelli restituiti e INOUT per un valore sia in ingresso sia in uscita. DELIMITER è un comando del client MySQL che permette di definire un corpo con più istruzioni terminate dal punto e virgola."

## Stored Function

### Quale problema risolve

Lo stesso calcolo scalare può servire in molte query. Copiare un'espressione complessa in ogni `SELECT`, `ORDER BY` o `WHERE` la rende inconsistente e difficile da mantenere.

### Perché esiste

Le espressioni SQL possono calcolare valori, ma l'SQL base non permette di nominare e riutilizzare centralmente un calcolo scalare personalizzato multi-step.

### Cos'è

Una stored function è una routine nominata memorizzata che accetta parametri in ingresso e deve restituire esattamente un valore scalare con `RETURN`. Può essere invocata ovunque MySQL accetti un'espressione, inclusa una lista `SELECT`. Non ha parametri `OUT` o `INOUT`.

`DETERMINISTIC` dichiara che la funzione restituisce lo stesso risultato per gli stessi valori in ingresso. `NOT DETERMINISTIC` dichiara che potrebbe non farlo — per esempio perché legge tabelle mutabili, usa l'ora corrente o usa casualità. Questa dichiarazione è una promessa a MySQL, non qualcosa che MySQL verifica automaticamente.

### Sintassi

```sql
DELIMITER //

CREATE FUNCTION nome_funzione(p_valore DECIMAL(10,2))
RETURNS DECIMAL(10,2)
DETERMINISTIC
NO SQL
BEGIN
    DECLARE v_risultato DECIMAL(10,2);
    SET v_risultato = p_valore;
    RETURN v_risultato;
END//

DELIMITER ;

SELECT nome_funzione(10.00);
```

### Esempio con codice

Questa funzione deterministica converte un voto d'esame italiano numerico in un punteggio normalizzato su 100.

```sql
DROP DATABASE IF EXISTS oral_function_demo;
CREATE DATABASE oral_function_demo;
USE oral_function_demo;

CREATE TABLE risultato_esame (
    id_studente BIGINT NOT NULL,
    materia VARCHAR(100) NOT NULL,
    voto TINYINT NOT NULL,
    lode BOOLEAN NOT NULL DEFAULT FALSE,
    PRIMARY KEY (id_studente, materia),
    CONSTRAINT chk_voto CHECK (voto BETWEEN 0 AND 30),
    CONSTRAINT chk_lode CHECK (lode = FALSE OR voto = 30)
) ENGINE = InnoDB;

INSERT INTO risultato_esame (id_studente, materia, voto, lode) VALUES
    (1, 'Informatica', 28, FALSE),
    (1, 'Italiano', 30, TRUE),
    (2, 'Informatica', 16, FALSE);

DELIMITER //

CREATE FUNCTION voto_in_percentuale(
    p_voto TINYINT,
    p_lode BOOLEAN
)
RETURNS DECIMAL(5,2)
DETERMINISTIC
NO SQL
BEGIN
    IF p_voto IS NULL OR p_voto < 18 THEN
        RETURN 0.00;
    END IF;

    IF p_voto = 30 AND p_lode THEN
        RETURN 100.00;
    END IF;

    RETURN ROUND(p_voto / 30.0 * 100.0, 2);
END//

DELIMITER ;

SELECT id_studente,
       materia,
       voto,
       lode,
       voto_in_percentuale(voto, lode) AS punteggio_normalizzato
FROM risultato_esame
ORDER BY id_studente, materia;
```

### Quando usarla

Usare una funzione per un calcolo scalare stabile necessario direttamente nelle query, specialmente quando la coerenza centrale è più importante della portabilità del DBMS e la funzione è economica e senza effetti collaterali.

### Quando NON usarla

Non usare una funzione per flussi di lavoro multi-riga; usare una procedura. Non etichettare falsamente come `DETERMINISTIC` una funzione che legge tabelle o dipende dal tempo.

**Risposta orale:**

> "Una stored function è una routine che restituisce obbligatoriamente un singolo valore tramite RETURN e può essere usata come espressione in una SELECT. A differenza di una procedura, non usa parametri OUT o INOUT. DETERMINISTIC dichiara che, con gli stessi valori in ingresso, la funzione produce sempre lo stesso risultato; NOT DETERMINISTIC indica che il risultato può cambiare."

## Transazioni

### Quale problema risolve

Un'operazione di business può richiedere più scritture che devono riuscire o fallire come unità unica. Senza una transazione, un errore dopo la prima istruzione può lasciare memorizzata solo metà dell'operazione — per esempio denaro addebitato ma non accreditato.

### Perché esiste

Le singole istruzioni non bastano a esprimere un'unità tutto-o-niente che comprenda più istruzioni. Le transazioni definiscono il confine entro cui il DBMS coordina concorrenza, validazione, recupero e commit durevole.

### Cos'è

Una transazione è una sequenza di operazioni sul database trattata come un'unica unità logica di lavoro. Con un motore transazionale come InnoDB, `COMMIT` rende permanenti le modifiche riuscite; `ROLLBACK` annulla le modifiche non confermate.

Le proprietà ACID sono:

- **Atomicità:** tutte le operazioni della transazione hanno effetto, oppure nessuna.
- **Coerenza (Consistency):** una transazione confermata porta il database da uno stato valido a un altro, preservando gli invarianti dichiarati; l'applicazione deve comunque codificare le regole di business corrette.
- **Isolamento:** le transazioni concorrenti si comportano secondo un livello di isolamento che controlla quali effetti intermedi/concorrenti possono osservare.
- **Durabilità:** una volta che il commit ha successo, il DBMS preserva il risultato nonostante crash successivi.

I livelli di isolamento MySQL/InnoDB sono `READ UNCOMMITTED`, `READ COMMITTED`, `REPEATABLE READ` (predefinito di InnoDB) e `SERIALIZABLE`.

### Sintassi

```sql
START TRANSACTION;

-- Una o più istruzioni correlate

COMMIT;    -- rende permanenti tutte le modifiche
-- oppure
ROLLBACK;  -- annulla tutte le modifiche dal START TRANSACTION

-- Annullamento parziale opzionale:
SAVEPOINT prima_del_passo_opzionale;
ROLLBACK TO SAVEPOINT prima_del_passo_opzionale;
```

Un errore SQL **non** significa che ogni istruzione precedente venga automaticamente annullata. Il chiamante deve eseguire `ROLLBACK`, disconnettersi o usare un handler che esegue il rollback. Le DDL hanno anche un comportamento di commit implicito specifico di MySQL, quindi le modifiche allo schema vanno tenute fuori dalle transazioni di business.

### Esempio con codice

Questo trasferimento blocca entrambe le righe dei conti, verifica il saldo, addebita e accredita, scrive una riga nel registro, e annulla tutto se si verifica un'eccezione SQL.

```sql
DROP DATABASE IF EXISTS oral_transaction_demo;
CREATE DATABASE oral_transaction_demo;
USE oral_transaction_demo;

CREATE TABLE conto_bancario (
    id_conto BIGINT PRIMARY KEY,
    intestatario VARCHAR(100) NOT NULL,
    saldo DECIMAL(12,2) NOT NULL,
    CONSTRAINT chk_saldo_conto CHECK (saldo >= 0)
) ENGINE = InnoDB;

CREATE TABLE trasferimento_bancario (
    id_trasferimento BIGINT PRIMARY KEY AUTO_INCREMENT,
    id_conto_sorgente BIGINT NOT NULL,
    id_conto_destinazione BIGINT NOT NULL,
    importo DECIMAL(12,2) NOT NULL,
    data_trasferimento TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    CONSTRAINT chk_importo_trasferimento CHECK (importo > 0),
    CONSTRAINT fk_trasferimento_sorgente
        FOREIGN KEY (id_conto_sorgente) REFERENCES conto_bancario(id_conto),
    CONSTRAINT fk_trasferimento_destinazione
        FOREIGN KEY (id_conto_destinazione) REFERENCES conto_bancario(id_conto)
) ENGINE = InnoDB;

INSERT INTO conto_bancario (id_conto, intestatario, saldo) VALUES
    (1, 'Alice', 1000.00),
    (2, 'Bob', 200.00);

DELIMITER //

CREATE PROCEDURE trasferisci_fondi(
    IN p_sorgente BIGINT,
    IN p_destinazione BIGINT,
    IN p_importo DECIMAL(12,2)
)
BEGIN
    DECLARE v_saldo_sorgente DECIMAL(12,2);
    DECLARE v_conti_trovati INT;

    DECLARE EXIT HANDLER FOR SQLEXCEPTION
    BEGIN
        ROLLBACK;
        RESIGNAL;
    END;

    IF p_sorgente = p_destinazione OR p_importo <= 0 THEN
        SIGNAL SQLSTATE '45000'
            SET MESSAGE_TEXT = 'Trasferimento non valido';
    END IF;

    START TRANSACTION;

    SELECT COUNT(*)
    INTO v_conti_trovati
    FROM conto_bancario
    WHERE id_conto IN (p_sorgente, p_destinazione);

    IF v_conti_trovati <> 2 THEN
        SIGNAL SQLSTATE '45000'
            SET MESSAGE_TEXT = 'Conto sorgente o destinazione inesistente';
    END IF;

    -- Blocco in ordine deterministico per ridurre il rischio di deadlock.
    SELECT id_conto
    FROM conto_bancario
    WHERE id_conto IN (p_sorgente, p_destinazione)
    ORDER BY id_conto
    FOR UPDATE;

    SELECT saldo
    INTO v_saldo_sorgente
    FROM conto_bancario
    WHERE id_conto = p_sorgente;

    IF v_saldo_sorgente < p_importo THEN
        SIGNAL SQLSTATE '45000'
            SET MESSAGE_TEXT = 'Fondi insufficienti';
    END IF;

    UPDATE conto_bancario
    SET saldo = saldo - p_importo
    WHERE id_conto = p_sorgente;

    UPDATE conto_bancario
    SET saldo = saldo + p_importo
    WHERE id_conto = p_destinazione;

    INSERT INTO trasferimento_bancario
        (id_conto_sorgente, id_conto_destinazione, importo)
    VALUES
        (p_sorgente, p_destinazione, p_importo);

    COMMIT;
END//

DELIMITER ;

CALL trasferisci_fondi(1, 2, 150.00);

SELECT * FROM conto_bancario ORDER BY id_conto;
SELECT * FROM trasferimento_bancario ORDER BY id_trasferimento;

-- Chiamare trasferisci_fondi(2, 1, 10000.00) genererebbe un errore.
-- L'EXIT handler esegue ROLLBACK, quindi né i saldi né il registro cambiano.
```

### Quando usarle

Usare le transazioni ogni volta che più letture/scritture formano un'unica unità che preserva un invariante: trasferimenti, ordini con aggiornamento stock, prenotazioni con allocazione capacità, o inserimenti padre/dettaglio. Mantenere le transazioni brevi e acquisire i lock in ordine coerente.

### Quando NON usarle

Non tenere una transazione aperta mentre si aspetta input dell'utente o chiamate di rete esterne; mantiene i lock e aumenta la contesa. Non assumere che motori non transazionali possano fare rollback. Una transazione non può nemmeno riparare logica di business sbagliata: garantisce che le operazioni scelte siano atomiche, non che siano semanticamente corrette.

**Risposta orale:**

> "Una transazione è una sequenza di operazioni trattata come un'unica unità logica. Con START TRANSACTION si apre la transazione, COMMIT rende definitive tutte le modifiche e ROLLBACK annulla quelle non confermate. Le proprietà ACID sono atomicità, cioè tutto o niente; consistenza, cioè rispetto dei vincoli; isolamento tra operazioni concorrenti; e durabilità dopo il commit. Se un passaggio fallisce, bisogna eseguire il rollback per evitare un risultato parziale."

---

## Priorità di studio

### Must know

- **Definizione di trigger, timing/eventi e `OLD`/`NEW`.**

  **Risposta orale:**
  > "Un trigger è un oggetto della base di dati associato a una tabella, eseguito automaticamente per ogni riga interessata da un evento INSERT, UPDATE o DELETE. Un trigger BEFORE può validare o modificare i valori NEW; un trigger AFTER opera dopo la modifica riuscita. In UPDATE sono disponibili sia OLD sia NEW."

- **Interfaccia della stored procedure:** `IN`, `OUT`, `INOUT`, `DELIMITER` e `CALL`.

  **Risposta orale:**
  > "Una stored procedure è una routine memorizzata nel DBMS e invocata esplicitamente con CALL. Può contenere più istruzioni SQL e usare parametri IN, OUT e INOUT. DELIMITER è un comando del client che permette di definire un corpo contenente più punti e virgola."

- **Stored function vs procedura e determinismo.**

  **Risposta orale:**
  > "Una stored function restituisce obbligatoriamente un singolo valore e può essere usata come espressione in una SELECT. Una procedura, invece, rappresenta un'operazione e viene chiamata con CALL. DETERMINISTIC dichiara che, a parità di input, la funzione restituisce lo stesso risultato."

- **Transazioni e ACID:** `START TRANSACTION`, `COMMIT`, `ROLLBACK` e gestione degli errori.

  **Risposta orale:**
  > "Una transazione è un'unità logica di lavoro. L'atomicità impone tutto o niente; la consistenza conserva i vincoli; l'isolamento regola l'interazione tra transazioni concorrenti; la durabilità conserva i dati dopo il commit. In caso di errore bisogna eseguire il rollback dell'unità non completata."

### Should know

- `SIGNAL SQLSTATE '45000'`, handler delle eccezioni, `RESIGNAL` e blocco delle righe con `FOR UPDATE`.
- Perché i vincoli dichiarativi sono preferibili ai trigger quando possono esprimere la stessa regola.
- Perché i confini delle transazioni devono essere brevi e perché le DDL possono causare commit impliciti.

### Only if asked

- Savepoint, anomalie dettagliate di isolamento, caratteristiche di accesso ai dati delle routine, ordinamento dei trigger e restrizioni del binary logging sulle stored function.

---

## Fonti

- Conoscenza standard di MySQL 8.x (non dai PDF forniti).
