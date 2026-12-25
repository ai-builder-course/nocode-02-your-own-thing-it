# Wiring: come si legge un disegno

In questa sfida non si costruisce niente, quindi non c'è un'app da disegnare. Questo file è la chiave di lettura dei dieci disegni in `menu/`.

## Le quattro parti e il cameriere

| Parte | Cosa fa | Dove gira |
| --- | --- | --- |
| Sala | Ciò che chi visita vede e tocca: pagine, pulsanti, form | Il telefono o il browser di chi visita |
| Cucina | Tiene le regole e prende le decisioni | Un computer che non è di chi visita |
| Dispensa | Tiene le cose quando tutti vanno a casa: un database di tabelle | Il server di qualcuno |
| Fornitori | Cucine di altri: pagamenti, email, mappe, AI | Il computer di qualcun altro |
| Cameriere | Porta un ordine da una parte alla successiva, da un menu fisso. Il suo nome è API | Tra le parti |

## Una comanda ha cinque righe

1. Dove va: quale cucina, e quale piatto del suo menu.
2. Cosa voglio.
3. I dettagli.
4. Chi sono, spesso niente.
5. Cosa voglio in cambio.

La risposta ha un numero di stato. La sua prima cifra ti dice da che parte guardare: 2 ha funzionato, 4 è colpa tua, 5 è della cucina.

## Le sette forme

Una forma sono le parti che un'app ha, e dove girano.

| Forma | Cos'è |
| --- | --- |
| 1. Una pagina | Una sala e nient'altro. Non ricorda niente |
| 2. Una pagina con dati live | Una pagina che chiede alla cucina di qualcun altro, come il meteo. Non tiene niente di suo |
| 3. Un'app completa | La sua cucina e la sua dispensa. Ricorda, e può sapere chi sei |
| 4. Uno script locale | Lavora sul tuo dispositivo, con i tuoi file. Si ferma quando chiudi il coperchio |
| 5. Un'automazione | Un piccolo job che gira con l'orologio, sul computer di qualcun altro |
| 6. Un assistente | Risponde alle domande dai tuoi documenti, e dice quando non può |
| 7. Tante porte, una cucina | Un sito, un'app per telefono e un assistente che chiedono tutti alla stessa cucina |

**Quando una pagina diventa un'app completa?** Quando deve ricordare quello che le persone ci fanno, o sapere chi sono.

## Chiavi

In questa cartella non ce ne sono. Non copiare mai una comanda in una conversazione: può contenere qualcosa su di te.

## Cosa esce dal portatile

Niente. Leggi e disegni soltanto.

## Posti

Qui è tutto sul portatile. Claude lo dice.
