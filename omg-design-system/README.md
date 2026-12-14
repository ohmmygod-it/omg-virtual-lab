# OhmMyGod.it — Design System / Hybrid Lab 0.9

## Installazione su GitHub Pages

1. Estrai lo ZIP. Contiene la cartella `omg-design-system/`.
2. Nel repository `ohmmygod-it/omg-virtual-lab`, nella sorgente già usata da GitHub Pages, carica la cartella completa. Se esiste già, aggiornane i file mantenendo la struttura. Non sostituire l’index.html principale del Virtual Lab.
3. Commit dei file; nessun npm, compilazione, libreria esterna o database.
4. Quando GitHub Pages avrà pubblicato il commit, se la sorgente è quella attuale, la pagina sarà raggiungibile da `https://ohmmygod-it.github.io/omg-virtual-lab/omg-design-system/`.

Il master si può aprire anche direttamente dal disco; la libreria dinamica richiede HTTP(S) per leggere il JSON. Per una prova locale, apri un terminale nella cartella estratta `omg-design-system` e lancia `python3 -m http.server 8000`, poi visita `http://localhost:8000/`. Nessun deploy effettuato da questa consegna.

## Pagine e file condivisi
- `index.html` — Master Article 0.9, campionario PWM con 20 sezioni e interazioni originali.
- `illustrazioni.html` — unica libreria, alimentata dal JSON centrale, con ricerca, filtri, revisione, download SVG e copia HTML.
- `componenti.html` — vecchio indirizzo mantenuto: reindirizza alla libreria già filtrata per componenti. Nessun doppio catalogo.
- `assets/omg.css` — foglio di stile comune; `assets/site.js` — testata e footer condivisi, con fallback HTML nelle pagine esistenti.
- `assets/omg.js` — interazioni dell’articolo; `assets/catalogo.js` — catalogo dinamico e revisione locale.
- `assets/logo.svg` — marchio vettoriale comune.
- `assets/illustrations/` — SVG riutilizzabili e indice `catalogo.json`.
- `assets/pwm-demo.ino` — sketch dimostrativo; `templates/spot-illustration.html` — blocco con immagine accanto al testo.

## Identità grafica
Nero grafite per header, footer, simulazioni e codice; bianco per testata editoriale e corpo. Box grigi, accenti LED, illustrazioni trasparenti. Logo O/M/G corallo, minuscole bianche, punto giallo, it verde e tre LED verticali. Arial 19 px desktop / 18 px mobile; sottolineature cromatiche; vita reale 🚶 e laboratorio 🧪. Il pannello dell’illustrazione hero rimane scuro.

## Libreria unica: aggiornamento
- Per migliorare un disegno esistente, sostituisci il file SVG mantenendo nome e significato. Tutte le pagine che richiamano quell’URL riceveranno la nuova versione dopo il deploy e l’eventuale scadenza della cache; copie incorporate e file offline non si aggiornano.
- Per aggiungere un disegno, carica un nuovo SVG in `assets/illustrations/` e aggiungi un record a `catalogo.json` con `id` (uguale al nome del file senza .svg, minuscolo con trattini), `name`, `category`, `description`, `alt`, `base` e `status`. La pagina genera automaticamente le schede e le categorie. Non modificare HTML.
- Per la revisione usa i selettori delle schede. Le valutazioni sono locali al browser, non sincronizzate; non modificano le immagini. Esporta il JSON e sostituisci l’indice su GitHub per condividere le valutazioni. Tutte le immagini restano visibili nel catalogo; lo stato è informativo. Per le immagini in lavorazione, tieni i nuovi file fuori dal percorso usato dagli articoli fino all’approvazione.
- Copia HTML genera un riferimento assoluto all’immagine quando pubblicata via HTTP(S). Per prove locali restituisce il percorso del server locale; quando apri dal sito GitHub, restituisce l’URL GitHub. Non incorporare il contenuto SVG nell’articolo se desideri aggiornamenti centralizzati.
- SVG: viewBox 0 0 220 170, sfondo trasparente, contorni grafite, colori pieni. Bozzetti editoriali, non schemi di cablaggio: consultare datasheet per piedinature e dettagli reali.

## Catalogo moduli del master
- `start` — Obiettivi, prerequisiti, disclaimer
- `mappa` — Mappa concettuale e percorso
- `teoria` — Teoria, formule, figura, esempio svolto
- `componenti` — Scheda componente, simbolo, caratteristiche
- `vita` — Applicazioni, curiosità, approfondimento
- `sim` — Simulatore, slider, preset, grafico dinamico
- `esempio` — Domanda esplorativa, indizio, soluzione a scomparsa
- `tabella` — Tabella tecnica e grafico
- `coding` — Sintassi, parametri, codice copiabile
- `quiz` — Quiz singolo, feedback immediato
- `levelup` — Domanda avanzata e approfondimento
- `challenge` — Challenge, checklist e avanzamento
- `test` — Test multiplo, punteggio, correzione, reset
- `lab` — BOM, schema, procedura, tabella compilabile, export CSV
- `quaderno` — Consegna, documentazione, stampa
- `faq` — FAQ, contenuti espandibili
- `glossario` — Definizioni e acronimi
- `risorse` — Download, risorse esterne, slot media e Moodle
- `continua` — Articoli correlati e navigazione
- `crediti` — Fonti, crediti, versione, privacy

Duplica il master solo per creare nuove lezioni, conserva i moduli necessari, aggiorna l'indice, gli ID e i link. Più istanze dello stesso simulatore richiedono ID distinti e adattamento dell'inizializzatore. Test e misure restano locali e non persistenti; video e Moodle sono slot dimostrativi. Il simulatore è un modello ideale.
