# Secondo Esonero di Laboratorio - Reti di Calcolatori (ITPS A-K) a.a. '26-27

## Obiettivo

Migrare a **UDP** l'applicazione client/server del primo esonero, in cui il server è un **convertitore di valute**. Il punto di partenza è la soluzione TCP che avete consegnato (da soli o in coppia): le strutture `conversion_request_t` e `conversion_response_t`, la conversione e il log del server restano gli stessi; cambiano:

- il trasporto: datagrammi UDP inviati con `sendto()` e ricevuti con `recvfrom()`;
- `-s`, che accetta sia un **nome** di host (es. `localhost`) sia un indirizzo IP (es. `127.0.0.1`), e la riga di output del client, che riporta il nome e l'indirizzo IP del server;
- il client, che attende la risposta per al massimo `TIMEOUT_SEC` secondi;
- client e server **validano i datagrammi** ricevuti (sezione 6).

La specifica è data da questo testo, da leggere insieme a:

1. il file [`protocol.h`](client-project/src/protocol.h) (già fornito, **non modificare** le definizioni);
2. il diagramma di sequenza;
3. la tabella degli esempi, che fa fede per il formato di input e output.

> [!IMPORTANT]
> Può svolgere questo esonero solo chi ha consegnato e superato il primo esonero (TCP).

> [!NOTE]
> **Aggiornamento dell'11/12/2026**: il nome del server va risolto con `getaddrinfo()` e l'indirizzo IP convertito in stringa con `getnameinfo()`, come visto a lezione, al posto delle funzioni deprecate `gethostbyname()` e `inet_ntoa()` (sezione 4). Per questo su Windows i `main.c` includono `<winsock2.h>` e `<ws2tcpip.h>` invece di `<winsock.h>`: se avete già iniziato, sostituite il blocco di `#include` iniziale con quello aggiornato del template.

## 1. Protocollo

Le strutture `conversion_request_t` e `conversion_response_t`, i codici di stato e le costanti sono definiti in [`protocol.h`](client-project/src/protocol.h). Client e server si scambiano queste strutture rispettando queste regole:

- ogni messaggio viaggia in **un solo datagramma UDP**: la richiesta è un datagramma di `sizeof(conversion_request_t)` byte, la risposta un datagramma di `sizeof(conversion_response_t)` byte;
- l'importo è un `float`: nel campo `amount` viaggiano i suoi 32 bit (vedi lezione *Costruzione di messaggi*);
- i campi `uint32_t` vanno convertiti in **network byte order** prima dell'invio e riconvertiti dopo la ricezione;
- in caso di errore (`status != STATUS_OK`) il server invia `amount = 0`;
- i codici valuta sono accettati senza distinzione tra maiuscole e minuscole: il client li invia come ricevuti e li stampa in maiuscolo, il server li riporta nel log come ricevuti.

## 2. Diagramma di sequenza

```mermaid
sequenceDiagram
    autonumber
    actor U as Utente
    participant C as Client
    participant S as Server

    U->>C: client-project -r "eur usd 100.5"
    Note over C: parsing argomenti<br/>importo = 100.5
    Note over C: risolve il nome del server<br/>localhost → 127.0.0.1
    C->>S: sendto(conversion_request_t { "eur", "usd", 100.5 })
    Note over S: stampa log richiesta
    Note over S: valida valute e importo<br/>converte con convert()
    S->>C: sendto(conversion_response_t { STATUS_OK, 109.04 })
    Note over C: stampa risultato
    Note over C: closesocket()
```

Il server risponde a una richiesta alla volta e non termina mai.

## 3. Conversione (server)

Il server conosce le valute della tabella, con tassi fittizi rispetto all'euro. Per ogni valuta, la colonna **1 EUR =** dice quante unità di quella valuta vale 1 euro:

| Code | 1 EUR = |
|---|---|
| `EUR` | 1 EUR |
| `USD` | 1.085 USD |
| `GBP` | 0.855 GBP |
| `CHF` | 0.945 CHF |
| `JPY` | 162 JPY |
| `CAD` | 1.48 CAD |
| `AUD` | 1.65 AUD |
| `CNY` | 7.8 CNY |

Ricevuta una richiesta `FROM TO importo`, il server esegue **in quest'ordine** i controlli:

1. cerca `FROM` e `TO` nella tabella, senza distinguere maiuscole e minuscole (`eur` e `EUR` sono la stessa valuta). Se uno dei due manca → `STATUS_INVALID_CURRENCY`;
2. se `importo` non è compreso tra 0 (escluso) e `MAX_AMOUNT` (incluso) → `STATUS_INVALID_AMOUNT`;
3. altrimenti risponde `STATUS_OK` con l'importo convertito:

   **risultato = importo × tasso(TO) / tasso(FROM)**

   Esempio: 100.5 EUR → USD = 100.5 × 1.085 / 1 = 109.04 USD

Per la tabella e il calcolo usate **esattamente** questo codice:

<!-- codice-imposto -->
```c
typedef struct {
    const char *code;
    double rate;    // 1 EUR = rate units of this currency
} rate_t;

static const rate_t RATES[] = {
    {"EUR", 1.0},   {"USD", 1.085}, {"GBP", 0.855}, {"CHF", 0.945},
    {"JPY", 162.0}, {"CAD", 1.48},  {"AUD", 1.65},  {"CNY", 7.8},
};

/*
 * Converts an amount from one currency to another.
 * Example: 100.5 EUR -> USD is convert(100.5f, 1.0, 1.085) = 109.04 USD
 */
float convert(float amount, double rate_from, double rate_to) {
    return (float)(amount * rate_to / rate_from);  // double math: same result on every machine
}
```

## 4. Interfaccia da riga di comando

```
client-project [-s server] [-p port] -r "FROM TO importo"
server-project [-p port]
```

| Opzione | Default |
|---|---|
| `-s` | `DEFAULT_SERVER_NAME` |
| `-p` | `SERVER_PORT` |

> [!WARNING]
> L'opzione `-p` **non è opzionale da implementare**, né nel client né nel server: le parentesi quadre indicano solo che, se non la si passa, si usa `SERVER_PORT`. La correzione avvia il server con `-p` e una porta diversa da `SERVER_PORT`: se `-p` non è implementata, client e server non comunicano e l'esito è **negativo**.

Il valore di `-s` può essere un nome di host o un indirizzo IP. Il client lo risolve con **`getaddrinfo()`**, che accetta entrambi, chiedendo un indirizzo IPv4 (`ai_family = AF_INET`); ricava la stringa dell'indirizzo con **`getnameinfo()`** e il flag `NI_NUMERICHOST`, e libera il risultato di `getaddrinfo()` con `freeaddrinfo()`. Anche il server ricava con `getnameinfo()` l'IP del client da stampare nel log. **Non sono ammesse le funzioni deprecate** `gethostbyname()`, `gethostbyaddr()`, `inet_addr()` e `inet_ntoa()`.

La riga di output del client ha la forma

```
Ricevuto risultato dal server <nome> (ip <ip>). <risultato>
```

dove `<nome>` è la stringa passata con `-s` (o `DEFAULT_SERVER_NAME`) e `<ip>` è l'indirizzo risolto. Se la risoluzione fallisce, il client stampa un errore ed esce con `EXIT_FAILURE`.

Il client invia la richiesta con `sendto()` e riceve la risposta con `recvfrom()`: **non usate `connect()`** sul socket UDP.

**Codici di uscita**: client e server terminano con le costanti `EXIT_SUCCESS` ed `EXIT_FAILURE` di `<stdlib.h>`, non con valori numerici. Il client esce con `EXIT_SUCCESS` solo quando stampa una riga `Ricevuto risultato dal server ...`, compresi i casi `Valuta non supportata` e `Importo non valido`; in tutti gli altri casi esce con `EXIT_FAILURE`. Il testo dei messaggi di errore è libero (stampateli su `stderr`); fa eccezione la riga `Uso: ...` della sezione 7, che ha un testo fisso e va su `stdout`.

## 5. Timeout (client)

Con UDP il client non ha modo di sapere se il server è in ascolto: senza un timeout, `recvfrom()` resterebbe bloccata per sempre. Subito dopo aver creato il socket, impostate il timeout di ricezione usando **esattamente** questo codice (sostituendo `my_socket` con il nome del vostro socket):

<!-- codice-imposto -->
```c
#if defined WIN32
	DWORD timeout = TIMEOUT_SEC * 1000;
#else
	struct timeval timeout = { TIMEOUT_SEC, 0 };
#endif
	setsockopt(my_socket, SOL_SOCKET, SO_RCVTIMEO, (const char *) &timeout, sizeof(timeout));
```

Se `recvfrom()` fallisce (timeout scaduto o errore), il client stampa un errore ed esce con `EXIT_FAILURE`.

> [!WARNING]
> Il codice sopra **imposta solo il timeout**: non gestisce il caso in cui scade. Allo scadere di `TIMEOUT_SEC` secondi `recvfrom()` smette di attendere e restituisce `-1`: dovete **controllare il valore restituito da `recvfrom()`** e, se è negativo, stampare un errore su `stderr`, chiudere il socket e uscire con `EXIT_FAILURE`. Senza questo controllo il client prosegue senza una risposta valida.

## 6. Validazione dei datagrammi

Con UDP chiunque può inviare un datagramma a un socket, di qualsiasi dimensione. Client e server non si fidano di ciò che ricevono:

1. **Server**: un datagramma di dimensione diversa da `sizeof(conversion_request_t)` viene ignorato: nessuna risposta e nessuna riga di log. Lo stesso vale se `recvfrom()` restituisce un errore. In nessun caso il server termina: resta in attesa della richiesta successiva.
2. **Client**: la risposta deve provenire dallo stesso indirizzo IP **e** dalla stessa porta a cui è stata inviata la richiesta. Confrontate i campi `sin_addr.s_addr` e `sin_port` dell'indirizzo restituito da `recvfrom()` con quelli del server, non l'intera struttura `sockaddr_in` (su macOS contiene un campo in più, `sin_len`).
3. **Client**: la risposta deve avere dimensione `sizeof(conversion_response_t)`.

Se la regola 2 o la 3 non è rispettata, il client stampa un errore ed esce con `EXIT_FAILURE`.

> [!TIP]
> `recvfrom()` scrive al massimo tanti byte quanti ne contiene il buffer. Con un datagramma più lungo, su Linux e macOS lo tronca senza errore, su Windows restituisce un errore. Per accorgervi che un datagramma è troppo lungo, ricevete in un buffer più grande del messaggio atteso e controllate il valore restituito. Su Windows `recvfrom()` può fallire anche per altri motivi (ad esempio dopo un `sendto()` verso un client che ha già chiuso il socket): per questo il server non deve mai terminare per un errore di `recvfrom()`.

## 7. Esempi

Server avviato con `server-project`, client avviato con `client-project -r ...` (quindi il server è `DEFAULT_SERVER_NAME`, cioè `localhost`). La colonna **Log server** riporta l'output del server per la stessa richiesta.

| `-r` | Output client | Log server |
|---|---|---|
| `"EUR USD 100"` | `Ricevuto risultato dal server localhost (ip 127.0.0.1). 100.00 EUR = 108.50 USD` | `Richiesta 'EUR USD 100.00' dal client ip 127.0.0.1` |
| `"eur usd 100.5"` | `Ricevuto risultato dal server localhost (ip 127.0.0.1). 100.50 EUR = 109.04 USD` | `Richiesta 'eur usd 100.50' dal client ip 127.0.0.1` |
| `"USD EUR 100"` | `Ricevuto risultato dal server localhost (ip 127.0.0.1). 100.00 USD = 92.17 EUR` | `Richiesta 'USD EUR 100.00' dal client ip 127.0.0.1` |
| `"GBP JPY 1000"` | `Ricevuto risultato dal server localhost (ip 127.0.0.1). 1000.00 GBP = 189473.69 JPY` | `Richiesta 'GBP JPY 1000.00' dal client ip 127.0.0.1` |
| `"JPY EUR 5000"` | `Ricevuto risultato dal server localhost (ip 127.0.0.1). 5000.00 JPY = 30.86 EUR` | `Richiesta 'JPY EUR 5000.00' dal client ip 127.0.0.1` |
| `"CHF CHF 12.34"` | `Ricevuto risultato dal server localhost (ip 127.0.0.1). 12.34 CHF = 12.34 CHF` | `Richiesta 'CHF CHF 12.34' dal client ip 127.0.0.1` |
| `"EUR USD 100000"` | `Ricevuto risultato dal server localhost (ip 127.0.0.1). 100000.00 EUR = 108500.00 USD` | `Richiesta 'EUR USD 100000.00' dal client ip 127.0.0.1` |
| `"EUR XYZ 10"` | `Ricevuto risultato dal server localhost (ip 127.0.0.1). Valuta non supportata` | `Richiesta 'EUR XYZ 10.00' dal client ip 127.0.0.1` |
| `"XYZ USD 0"` | `Ricevuto risultato dal server localhost (ip 127.0.0.1). Valuta non supportata` | `Richiesta 'XYZ USD 0.00' dal client ip 127.0.0.1` |
| `"EUR USD -5"` | `Ricevuto risultato dal server localhost (ip 127.0.0.1). Importo non valido` | `Richiesta 'EUR USD -5.00' dal client ip 127.0.0.1` |
| `"EUR USD 0"` | `Ricevuto risultato dal server localhost (ip 127.0.0.1). Importo non valido` | `Richiesta 'EUR USD 0.00' dal client ip 127.0.0.1` |
| `"EUR USD 100000.01"` | `Ricevuto risultato dal server localhost (ip 127.0.0.1). Importo non valido` | `Richiesta 'EUR USD 100000.01' dal client ip 127.0.0.1` |

Se `-r` manca o il suo argomento non è nel formato `"FROM TO importo"` (codice valuta non composto da 3 lettere, importo non numerico, campi mancanti o in più), oppure se la riga di comando contiene un'opzione sconosciuta o una porta non valida, il client **non risolve il nome e non contatta il server**, stampa su `stdout` (ad esempio con `printf()`, come le righe `Ricevuto risultato ...`)

```
Uso: client-project [-s server] [-p port] -r "FROM TO importo"
```

ed esce con `EXIT_FAILURE`.

Con `-s 127.0.0.1` l'output del primo esempio diventa `Ricevuto risultato dal server 127.0.0.1 (ip 127.0.0.1). 100.00 EUR = 108.50 USD`.

> [!WARNING]
> L'output deve corrispondere **carattere per carattere** a quello degli esempi: lingua italiana, spazi, punteggiatura, due cifre decimali, nessun messaggio aggiuntivo.
> Se il nome del server non si risolve, la risposta non arriva entro `TIMEOUT_SEC` secondi o non è valida (mittente o dimensione errati, codice di stato sconosciuto), il client stampa un errore su `stderr` ed esce con `EXIT_FAILURE` (sezione 4).

## 8. Requisiti

1. Il codice compila ed esegue su **Windows, Linux e macOS**, nei progetti Eclipse CDT forniti.
2. Il client è compatibile con il server di riferimento e il server con il client di riferimento, usati per la correzione.
3. Il codice è privo di buffer overflow, memory leak e comportamento indefinito.

## Consegna

- **Scadenza**: 21 dicembre 2026, ore 23:59
- **Form di prenotazione / consegna**: [link](https://docs.google.com/forms/d/e/1FAIpQLSf-vOEtJGrMxmw_C50LnXkS63_U-BKKYDlL66JK2whxfnbdgQ/viewform) (Ctrl/Cmd-clic per aprire in una nuova scheda)
- **Formato**: link al repository GitHub **privato**, con l'utente `correttore-lab-reti` aggiunto come collaboratore in lettura (vedi README)
- **Risultati**: [link](https://collab-uniba.github.io/correzione_esonero_reti_udp_itps_A-K_26-27/aggregate-report.html) (Ctrl/Cmd-clic per aprire in una nuova scheda)
- **Note**:
   - Si può lavorare da soli o in coppia; chi lavora in coppia fa una sola consegna
   - Non è necessario ricompilare il form di consegna dopo aggiornamenti al repository
   - La pagina dei risultati si aggiorna ogni ora

> [!CAUTION]
> Il repository consegnato deve essere **privato**. Un repository **pubblico** rende il codice copiabile da chiunque: la prova ha **esito negativo**, a meno che il repository non venga reso privato immediatamente (Settings → General → Danger Zone → Change repository visibility).

_Ver. 0.4.0_
