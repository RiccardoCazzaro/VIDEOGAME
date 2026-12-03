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

```text
tipi.h

utils.h
utils.c

squadra.h
squadra.c

mappa.h
mappa.c

spedizione.h
spedizione.c

luoghi.h
luoghi.c

faro.h
faro.c

partita.h
partita.c

menu.h
menu.c

main.c
