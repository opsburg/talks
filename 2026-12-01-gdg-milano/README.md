# Una sola strada per la produzione

GDG Cloud Milano × GDG Milano, 1 dicembre 2026, Avolta · Rozzano. Talk singolo da 45 minuti, domande comprese.

Sottotitolo: *Vibe coding sì, ma senza scappare dalle regole aziendali.*

## Aprire il deck

Apri `index.html` nel browser. Il deck gira su [reveal.js](https://revealjs.com) 5.1.0, caricato da cdnjs insieme ai font (Outfit e Nunito da Google Fonts): serve la connessione.

| Tasto | Azione |
|---|---|
| → · Spazio · Invio · clic | avanti (prima i clic della slide, poi la slide successiva) |
| ← · Backspace | indietro |
| S | apre la presenter view: slide corrente, anteprima della successiva, timer e note del relatore |
| F | schermo intero |
| O · Esc | panoramica di tutte le slide |
| B | schermo nero (pausa) |
| M | in copertina, attiva o spegne l’audio del reel (anche con un clic sul pulsante nel video) |
| Home | torna alla prima slide |

Con due schermi: apri il deck, premi S, sposta la presenter view sul tuo schermo e metti il deck a schermo intero sul proiettore. Le due finestre restano sincronizzate.

Per aprire direttamente una slide aggiungi il numero in fondo all'indirizzo: `index.html#/7`.

## Cosa c'è

- `slides/*.html`: una slide per file, con le note del relatore nel tag `<aside>` (in `index.html` diventa `<aside class="notes">`, il formato di reveal.js).
- `deck.json`: ordine delle slide e sezioni.
- `deck.css`: stile comune (colori, tipografia, animazioni).
- `assets/`: foto, logo e QR usati dalle slide.
- `index.html`: tutte le slide in un unico file per vederle in locale, montate da `slides/` con i percorsi delle immagini puntati su `assets/`.

## Fonte

La versione di lavoro è il deck Slides su claude.ai: https://claude.ai/artifact/Xe4V5m1wi4EQMS8pw3sQRF

Questa copia è allineata alla versione del 30 novembre 2026. Se cambi il deck online, riscarica `slides/`, `deck.json` e `deck.css` e rimonta `index.html`.

## Differenze rispetto al deck online

- Le icone (`<x-icon>`) su claude.ai le disegna il viewer. In `index.html` le disegna uno script in fondo al file, con SVG in stile Lucide (mappa `ICONS`). Se rimonti `index.html` tieni quello script, e se una slide usa un nome di icona nuovo aggiungilo alla mappa.
- Le modifiche fatte dopo il 30 novembre sono solo in `index.html`, non in `slides/`: le due slide sui numeri della shadow AI dopo la copertina (`partenza` e `numeri`), la slide sui dati e le normative (`dati`), la slide "costruire o adottare" dopo l'isola di controllo (`buildbuy`), la roadmap prima della chiusura (`roadmap`), la slide "Chi sono", le due pillole GDG separate in copertina, i ruoli per ogni azienda in "Chi sono", la slide Kubernetes con tre esempi di componenti iniettate, la ricetta "3 DevOps + il cloud", la topologia e le analisi trasversali unite in una slide, e senza le slide `infra` (GitOps), `analysis` e `gamified`, la firma in piè di pagina, le animazioni automatiche dell'iceberg e della slide dei cubi, lo zoom della copertina.

## Online

Il deck è pubblicato con GitHub Pages: https://opsburg.dev/talks/2026-12-01-gdg-milano/

Ogni push su `main` aggiorna la versione online. Il repo è pubblico, note del relatore comprese.
