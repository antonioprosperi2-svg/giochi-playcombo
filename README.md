https://www.playcombo.it/

# Giochi PlayCombo

## Descrizione

Strumenti e pagine per il catalogo di giochi HTML5 di [PlayCombo](https://www.playcombo.it/). I convertitori preparano i feed, `motore-playcombo-v4.js` mostra le schede nel browser, e la cartella `src/` contiene i modelli delle pagine del sito.

## Workflow

1. Apri un convertitore nel browser e incolla il feed (JSON).
2. Controlla il feed con `validate-feed.js` prima di usarlo.
3. Copia l'elenco generato nella pagina della categoria, dentro `src/`.
4. La pagina carica il motore, che filtra, pagina e apre i giochi.

## Contenuto del repository

* `convertitore-avanzato-v2.html`: convertitore HTML con validazione. Prepara il feed da incollare nella pagina.
* `convertitore-FUNZIONANTE.html`: convertitore HTML più corto, per lo stesso lavoro di parsing.
* `validate-feed.js`: controllo da terminale. Uso: `node validate-feed.js <file.json>`.
* `motore-playcombo-v4.js`: motore delle schede. Paginazione, ricerca, righe della home e apertura del gioco.
* `blocco-nav-fluttuante.html`: blocco fisso con il logo e la lente di ricerca.
* `src/`: modelli HTML delle pagine. Ci sono `home.html`, `arcade.html`, `puzzle.html`, `sparabolle.html`, `match-3.html`, `mahjong.html`, `quizzzz!.html`, `girls.html`, `sport.html`, `corse.html`, `carte e memori.html`, `super bubble shoots.html`, `avventura.html`, `platform.html`, `2048.html`, `Stickman.html`, `Giochi .io.html`, `Giochi multiplayer.html` e `Giochi shooting.html`.

## Come utilizzare

1. Apri `convertitore-avanzato-v2.html` (oppure `convertitore-FUNZIONANTE.html`) nel browser, incolla il feed e copia il risultato.
2. Incolla l'elenco nella pagina giusta dentro `src/`.
3. Collega `motore-playcombo-v4.js` a quella pagina.
4. Se ti serve il logo fisso con la lente, usa `blocco-nav-fluttuante.html`.
5. Prima di pubblicare, controlla la pagina nel browser: ricerca, cambio categoria e apertura di un gioco.

## Fork e ripubblicazione

I fork sono benvenuti. Se ripubblichi il progetto o un sito basato su questo codice, tieni il credito ad Antonio Prosperi e a PlayCombo con un link a https://www.playcombo.it/. Non presentarlo come il PlayCombo ufficiale e sostituisci gli ID partner di GamePix e GameMonetize con i tuoi. Un breve messaggio prima della pubblicazione è gradito.

## Licenza

MIT License. Copyright (c) 2026 Antonio Prosperi. Vedi [LICENSE](LICENSE).

Altri documenti: [CONTRIBUTING.md](CONTRIBUTING.md), [SECURITY.md](SECURITY.md), [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md), [CHANGELOG.md](CHANGELOG.md).
