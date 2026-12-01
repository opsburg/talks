# Una sola strada per la produzione

GDG Cloud Milano × GDG Milano, 1 dicembre 2026, Avolta · Rozzano. Talk singolo da 45 minuti, domande comprese.

Sottotitolo: *Vibe coding sì, ma senza scappare dalle regole aziendali.*

## Aprire il deck

Apri `index.html` nel browser. Serve la connessione solo per i font (Outfit e Nunito da Google Fonts).

| Tasto | Azione |
|---|---|
| → · Spazio · Invio · clic | avanti (prima i clic della slide, poi la slide successiva) |
| ← · Backspace | indietro |
| N | mostra o nasconde le note del relatore |
| F | schermo intero |
| Home | torna alla prima slide |

Per aprire direttamente una slide aggiungi il numero in fondo all'indirizzo: `index.html#7`.

## Cosa c'è

- `slides/*.html`: una slide per file, con le note del relatore nel tag `<aside>`.
- `deck.json`: ordine delle slide e sezioni.
- `deck.css`: stile comune (colori, tipografia, animazioni).
- `assets/`: foto, logo e QR usati dalle slide.
- `index.html`: tutte le slide in un unico file per vederle in locale, montate da `slides/` con i percorsi delle immagini puntati su `assets/`.

## Fonte

La versione di lavoro è il deck Slides su claude.ai: https://claude.ai/artifact/Xe4V5m1wi4EQMS8pw3sQRF

Questa copia è allineata alla versione del 30 novembre 2026. Se cambi il deck online, riscarica `slides/`, `deck.json` e `deck.css` e rimonta `index.html`.

## Differenze rispetto al deck online

- Le icone (`<x-icon>`) su claude.ai le disegna il viewer. In `index.html` le disegna uno script in fondo al file, con SVG in stile Lucide (mappa `ICONS`). Se rimonti `index.html` tieni quello script, e se una slide usa un nome di icona nuovo aggiungilo alla mappa.
- Le animazioni che entrano al cambio slide ripartono a ogni slide. Le transizioni tra una slide e l'altra non ci sono.

## Online

Il deck è pubblicato con GitHub Pages: https://opsburg.dev/talks/2026-12-01-gdg-milano/

Ogni push su `main` aggiorna la versione online. Il repo è pubblico, note del relatore comprese.
