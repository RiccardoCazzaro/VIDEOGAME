• **Progetto sufficiente**  
se permette di avviare una partita, genera la mappa con la spiaggia e
almeno 4 tipologie di terreni interni e permette di muoversi con le spedizioni, gestisce
il ciclo dei giorni, implementa almeno 2 dei 3 luoghi speciali, e la missione finale del
Faro.

• **Progetto buono**  
Se implementa il punto precedente, tutte le tipologie di terreni interni e
i luoghi speciali, il Laboratorio e il menu dei trucchi. Vanno gestiti anche casi speciali
come l’inserimento di mosse o valori non validi.

• **Progetto ottimo**  
se implementa correttamente tutti i punti precedentemente indicati e tutti i
requisiti rimanenti riportati nella specifica. Inoltre, la squadra deve essere implementata
mediante una lista dinamica (aggiunta di nuovi superstiti e rimozione dei naufraghi morti). La
verifica della sequenza di Tribonacci deve essere implementata mediante una funzione ricorsiva.
Infine, deve essere fornita una documentazione Doxygen esaustiva e completa del progetto.
  
**N.B. Le valutazioni terranno anche conto della qualita e correttezza dell’implementazione, come anche
della completezza delle regole e dei vincoli di gioco.
Importante: il progetto è di gruppo, ma la valutazione `e individuale: i componenti di un gruppo
potrebbero ricevere un voto diverso.
Tutti i membri del gruppo devono conoscere ogni riga del codice!**

# Naufraghi dell'Isola Perduta

Progetto di Introduzione alla Programmazione

## Descrizione

Il gioco è un videogioco testuale di sopravvivenza a turni.

Un gruppo di naufraghi approda su un'isola sconosciuta dopo il naufragio di una nave mercantile. Il giocatore deve guidare la squadra, esplorare l'isola, raccogliere risorse e recuperare gli oggetti necessari per riaccendere il faro prima dello scadere dei 30 giorni. 【1-aee157】

## Obiettivo

Per vincere è necessario:

- recuperare l'Olio per la lampada;
- recuperare la Lente del faro;
- recuperare la Chiave del faro;
- raggiungere il Faro;
- completare la missione finale.

La partita termina con una sconfitta se tutti i naufraghi muoiono oppure se viene raggiunto il giorno 30 senza aver completato la missione finale. 【1-aee157】

## Funzionalità implementate

### Menu principale

- Nuova partita
- Esci

### Gestione partita

- Inizializzazione della squadra
- Gestione del magazzino
- Conteggio dei giorni
- Fase serale
- Condizioni di vittoria e sconfitta

### Mappa

- Mappa 9x9 generata casualmente
- Bordi sempre composti da spiaggia
- Terreni interni generati tramite lancio di dado
- Posizionamento dei luoghi speciali
- Rivelazione e visita delle caselle

### Terreni implementati

- Spiaggia
- Foresta
- Palude
- Collina
- Sorgente

### Spedizioni

- Selezione di un naufrago
- Movimento tramite:
  - W (su)
  - A (sinistra)
  - S (giù)
  - D (destra)
  - R (rientro immediato)
- Massimo 8 passi per spedizione
- Risoluzione degli eventi delle caselle

### Eventi

- Raccolta di risorse
- Trappole
- Combattimenti
- Nuovi superstiti

### Luoghi speciali

- Relitto della nave
- Tana del Giaguaro

### Missione finale

- Accesso al Faro dopo aver ottenuto gli oggetti necessari
- Minigioco finale basato su Mastermind

## Struttura del progetto

# Progetto: sopravvivenza sull'isola (C99)

Legenda livelli:
- **S** = sufficiente (da fare subito)
- **B** = buono (da aggiungere dopo)
- **O** = ottimo (rifiniture finali)

## File del progetto

### `tipi.h` — S
Definizioni condivise da tutti i moduli: enum (terreni, stato della casella, esiti), struct (Naufrago, Magazzino, Casella, Mappa, Partita) e costanti (mappa 9x9, 30 giorni, 8 passi, salute max 10). Solo definizioni, nessuna funzione. Si scrive per primo e tutti e tre insieme.

### `utils.h` / `utils.c` — S
Funzioni di supporto usate ovunque: tiro del dado a 6 facce, inizializzazione di `srand`, lettura validata di numeri, caratteri e Si/No, pulizia dello schermo. Si fa subito perché sblocca gli altri moduli.
- B: rafforzare la gestione degli input non validi.

### `squadra.h` / `squadra.c` — S (O per la lista)
Gestione dei naufraghi: aggiunta con numero univoco che non si riusa, rimozione dei morti, ricerca per numero, conteggio dei vivi, scelta di un naufrago con almeno 3 salute.
- O: la squadra deve essere una lista dinamica (malloc/free).

### `mappa.h` / `mappa.c` — S
Generazione della mappa 9x9 (bordo di Spiaggia, Accampamento al centro, terreni interni con dado, Relitto e Faro sul bordo, Grotta e Tana a distanza di almeno 3, Sorgente forzata), stampa con `#` e legenda, rivelazione e visita delle caselle.
- B: terreno Sentiero con rivelazione a catena dei sentieri collegati.

### `spedizione.h` / `spedizione.c` — S
Spedizione di un naufrago: movimento con `w a s d r`, massimo 8 passi, stampa della mappa a ogni passo, eventi di Spiaggia, Foresta, Palude, Collina e Sorgente, combattimento, rientro al campo.
- B: Sentiero.

### `luoghi.h` / `luoghi.c` — S
Luoghi speciali: Relitto (Olio), Tana del Giaguaro (Chiave), Grotta di Corallo (Lente, con Tribonacci) e messaggio "Avete tutto il necessario". Per il Faro servono tutti e tre gli oggetti, quindi vanno fatti tutti.
- O: Tribonacci con funzione ricorsiva e parametro `profondita_abisso`.

### `faro.h` / `faro.c` — S
Missione finale: controllo delle condizioni (tre oggetti e 10 Legna) e Mastermind (codice di 4 cifre da 1 a 9, 8 tentativi, indizi, messaggio "La ruggine resiste ancora."), vittoria o perdita della Legna.

### `partita.h` / `partita.c` — S
Cuore del gioco: nuova partita (4 naufraghi, magazzino iniziale, Giorno 1), menu dell'accampamento, raccolta, riposo, Sera (consumo di cibo e acqua, morte, avanzamento del giorno), game over e fine al giorno 30.
- B: effetti serali di Rete per pesci e Cisterna, opzione Laboratorio nel menu.

### `laboratorio.h` / `laboratorio.c` — B
Costruzione di Corda, Infuso di erbe, Rete per pesci e Cisterna, con rifiuto e messaggio se le risorse non bastano.

### `menu.h` / `menu.c` — S (B per il resto)
Menu iniziale e messaggi di GAME OVER e vittoria.
- S: solo Nuova partita ed Esci (con conferma).
- B: Crediti, sequenza SOS per sbloccare Trucchi, menu Trucchi (salute, naufraghi, magazzino, mappa rivelata, missione finale).

### `main.c` — S
Poche righe: inizializza `srand` e chiama il menu iniziale.

## Livelli in sintesi

| Livello | Cosa si aggiunge |
|---|---|
| S | Partita, mappa con almeno 4 terreni interni, spedizioni, giorni e Sera, luoghi speciali, Faro |
| B | Tutti i terreni (Sentiero), Laboratorio, Trucchi, SOS, crediti, input non validi gestiti |
| O | Squadra con lista dinamica, Tribonacci ricorsivo, Doxygen completo, rifiniture |

## Da consegnare
- File `.zip` con codice sorgente C99, report (max 3 pagine) e documentazione Doxygen.
- Riga di compilazione per GCC (o Makefile), ad esempio: `gcc -std=c99 -Wall -Wextra *.c -o gioco`.
