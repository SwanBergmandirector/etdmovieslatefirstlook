# Vetrina premium ETD Movie (etdmovieslatefirstlook)

Sito statico pubblicato da Netlify (progetto `etdmovieslatefirstlook`): ogni push su `main`
va online in pochi secondi. Tutto il portale è in `index.html`; immagini in `assets/`
(le schede aggiunte a gennaio 2027 in `assets/img/slate/`, i dossier in `assets/docs/`).

## Regola del titolare: la vetrina segue i due siti
Quando si aggiorna il sito **ETD Movie** (etdmovie.com, la cui vetrina è etdmovie.com/slate)
o il sito **NEW DESIGN MOVIE**, anche questa vetrina va aggiornata. Entrambi i siti sono generati dal
repository `SwanBergmandirector/newdesignmovie-sito` (NEW DESIGN MOVIE nella radice, ETD MOVIE in `etd/`):
- film nuovo → aggiungerlo qui (sezione `<section class="film">`, voce nel menu «Progetti ▾»
  e oggetto nell'array `FILMS`, con `number`/`order` coerenti);
- trailer, video, locandine, testi del pitch cambiati → riportare la stessa modifica qui.

I titoli devono restare gli stessi di etdmovie.com/slate (oggi 21), nello stesso ordine e
con la stessa numerazione. Le schede di etdmovie.com/slate usano lo stesso template: si possono
copiare, ma `data-cover="..."` va trasformato in `url('...')` dentro lo `style` della cover
(qui non c'è lo script che lo carica) e i link relativi (`/pagina`) vanno resi assoluti verso
`https://etdmovie.com/`.

Prima di ogni push su `main` chiedere conferma al titolare: va subito online.
