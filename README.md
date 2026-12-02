# Reti DLX passo passo

Presentazione interattiva per studiare la **progettazione delle reti di interfacciamento del DLX** richiesta nella prova scritta di **Architettura dei calcolatori** (insegnamento *Calcolatori Elettronici T*), tenuto dal **prof. Stefano Mattoccia** nel Corso di Laurea in **Ingegneria Informatica** dell'**Università di Bologna**.

È un'unica pagina HTML (`index.html`), senza build e senza dipendenze da installare: si apre in qualsiasi browser moderno.

> **Materiale non ufficiale.** È stato realizzato da uno studente per lo studio personale. Non è prodotto, rivisto o approvato dal docente né dall'Università di Bologna. Per programma, regole d'esame e materiale didattico fa fede solo quanto pubblicato dal docente sui canali ufficiali del corso.

## Come aprirla

- **Online**: se GitHub Pages è attivo sulla repository, la pagina è servita all'indirizzo `https://<utente>.github.io/<nome-repository>/`.
- **In locale**: scarica `index.html` e aprilo con il browser.

Serve una connessione solo per i font (Google Fonts). Senza rete la pagina funziona lo stesso, con i font di sistema.

### Comandi

| Azione | Tasti / gesti |
|---|---|
| Slide successiva / precedente | `→` `←`, `PagGiù` `PagSu`, frecce della barra in basso, swipe |
| Prima / ultima slide | `Home` / `Fine` |
| Salto a una slide | clic su un segmento della barra di avanzamento |
| Risposta nel quiz | clic o tasti `1`–`4` |
| Domanda successiva nel quiz | `Invio` |

Ogni slide ha un indirizzo proprio (`#s-map`, `#s-quiz`, …), quindi si può linkare direttamente.

## Contenuto

Le slide sono 14, su un palco fisso 16:9 senza scroll. Gli esercizi e i dati vengono **solo dalle soluzioni ufficiali** del docente: 8 gennaio 2025, 23 dicembre 2025, 16 gennaio 2026 e 3 febbraio 2026. Tema chiaro e scuro seguono le impostazioni del sistema.

| # | Slide | Cosa si può fare |
|---|---|---|
| 1 | Il sistema completo | Schema DLX, memorie, porte, rete logica, INT_DLX. Ogni blocco è cliccabile |
| 2 | Mappa della memoria | Mappa degli esami ufficiali (o con taglie a scelta). Si accendono i bit BA31.. e si vede chi risponde |
| 3 | Decodifica semplificata | Decoder a porte AND con ingressi 0/1 cliccabili, propagazione livello per livello e tabella di verità |
| 4 | Byte enable e banchi | Generazione di BE3..BE0 da BA1, BA0 e dimensione dell'accesso (byte, half-word, word), con banchi e lane di BD |
| 5 | Porte con handshake | Diagrammi temporali di porta in input (STB, IBF, INT) e in output (OBF, ACK, INT) passo per passo |
| 6 | Trasferimento contemporaneo | Ciclo di lettura in cui la porta in output scrive con `WR = MEMRD` e `CS = CS_INPUT·OE` |
| 7 | FFD + MUX | Flip-flop D con clock `MEMRD*` e MUX su `CS_INPUT`, nelle varianti toggle (16 gen 2026) e registro ×8 (3 feb 2026) |
| 8 | Comparatore EQUAL | 8 XNOR + AND a 8 ingressi su bit cliccabili |
| 9 | INT_DLX | `INT_0·INT_1·OE* + INT_0·INT_1·INT_OUT·OE` con tabella di verità a 16 righe |
| 10 | Interrupt handler | Esecuzione riga per riga (`LHI`, `LBU`/`LHU`, `SB`/`SH`, `RFE`) e calcolatore di `LHI` + offset con segno |
| 11 | Rete del 3 febbraio 2026 | Simulazione della rete completa, fase per fase, con ACK della periferica |
| 12 | Risoluzione guidata su carta | Esame del 23 dicembre 2025 in 13 step: *cosa scrivere sul foglio*, *perché* ed *errore tipico da evitare* |
| 13 | Dal testo alla rete | Tabella "frase della traccia → pezzo di rete" |
| 14 | Quiz sugli esami ufficiali | Per un esame ufficiale scelto a caso, 9 domande a scelta multipla (mappa, decodifica, banchi, BE, INT_DLX, handler) con soluzione spiegata, punteggio e simulazione di INT_DLX |

## Convenzioni usate

Sono quelle delle soluzioni d'esame del corso:

- Mappa: blocchi da potenze di 2, allineati alla propria taglia. EPROM agli indirizzi bassi (contiene `00000000h`), RAM dall'alto, porte nel buco libero più grande.
- Decodifica semplificata: solo i bit alti che distinguono il blocco, più `·BEi` per il banco.
- Ogni blocco è fatto da 4 banchi da 8 bit. Un banco da 2ⁿ byte riceve `A[n−1..0] ← BA[n+1..2]`. Le EPROM hanno solo `RD` e `CS`.
- Reti sequenziali: FFD con clock `MEMRD*` e MUX con selettore `CS_INPUT` (1 = nuovo valore, 0 = mantieni).
- Handler a `00000000h`: i registri R20–R25 si usano senza salvarli e si termina con `RFE`.
- Notazione: `X*` indica il segnale negato, `·` l'AND.

Se trovi errori, apri una *issue*.

## Struttura

```
index.html   presentazione completa (HTML + CSS + JavaScript, nessuna dipendenza)
README.md    questo file
```
