# Leggio Scaletta (ScalettApp)

Note di progetto per Claude: riassumono le conversazioni precedenti, così non serve rileggerle.

## L'utente
- Musicista di una band swing/rock'n'roll (fiati, voce, chitarra, basso…). Probabilmente suona la tromba: i suoi file sono «Tromba in SIb».
- Scrive in italiano: rispondere in italiano, in modo semplice e senza termini tecnici. Non è un programmatore.
- Ha **solo un iPad** (Safari, app File). Le istruzioni vanno scritte per iPad, passo per passo.
- Chiede di essere avvisato **prima** di modifiche importanti quando lo dice esplicitamente (per esempio per il pedale).
- Vuole poter dare l'app ai compagni di band, che hanno altri strumenti e file nominati in modo diverso.

## Cosa fa l'app
Una pagina web (un solo `index.html`) da usare su iPad:
0. **Grafica (versione 6):** tre schede compatte con pallino numerato che diventa verde quando il passo è a posto. Spartiti: una riga «N spartiti ▾» (l'elenco si apre toccandola) + «＋ Aggiungi PDF». Scaletta: dopo «Fatto» il testo si chiude («14 brani · 2 set · Modifica testo»); l'abbinamento si rifà da solo mentre si scrive (500 ms). Pulsante rosso «Svuota» (`#setClear`, visibile solo se c'è testo): svuota il testo con la barra «Annulla» e apre il campo pronto per incollare. `runMatch` annulla l'abbinamento in attesa (`typeT`), altrimenti la barra «Annulla» spariva subito. Controlla: lista unica, una riga per brano (titolo, sotto il file scelto come testo con ▾ e un `<select>` invisibile sopra, a destra «Vedi»); etichetta solo se c'è un problema; ▲ ▼ ✕ e «＋ Aggiungi qui» solo dopo «Modifica» (classe `.editing`, pulsante «Fine»). L'utente ha approvato questa grafica: chiede un'interfaccia compatta, moderna, senza fronzoli e senza spiegazioni lunghe.
1. **Spartiti:** l'utente aggiunge i PDF dall'app File. Restano salvati sull'iPad (IndexedDB `leggio-scaletta`, store `pdfs`, record `{id, name, size, added, data: ArrayBuffer}`). Si salva un ArrayBuffer e non un Blob perché Safari non riusciva a rileggere i Blob («Non riesco ad aprire questo PDF»). Il codice legge ancora il vecchio campo `blob` per compatibilità.
   - **Cartelle:** Safari su iPad non permette di scegliere una cartella. Si carica un **.zip** (nell'app File: tieni premuta la cartella → «Comprimi»). `unzipPdfs` legge l'indice dello zip e scompatta con `DecompressionStream('deflate-raw')` (Safari 16.4+); ignora `__MACOSX`, `._*` e i file che non sono PDF. Durante il caricamento `#libCount` mostra «Aggiungo N di M…», poi «＋ N spartiti aggiunti».
2. **Scaletta:** si incolla un testo libero. `parseSetlist` toglie la numerazione («1.», «2)»), mette da parte le note tra parentesi («( Baritono )», «( BIS )») come chip e riconosce i separatori («2 set», «secondo set», «Set 2», «bis», «pausa»…). Gestisce anche due brani sulla stessa riga dopo una «)» (per esempio «…band )13. 5-10-15 hours»).
3. **Abbinamento fuzzy** titolo ↔ nome file (blocco `/*MATCH-START*/ … /*MATCH-END*/`):
   - `parseFileName` toglie `.pdf`, trasforma `_` in spazi, toglie numeri iniziali, toglie «in SIb/Mib/Do/C…» e le parole di strumento/parte in fondo (insieme `NOISE`: tromba, sax, baritono, chitarra, basso, fiati, voce, copia…; numeri di parte 1–4 solo se sono l'ultima parola). Restituisce `{title, part}`.
   - Normalizzazione: minuscole, niente accenti né apostrofi (she's→shes, tain't→taint), `&`→and, n/e→and.
   - Punteggio = max(somiglianza dell'intera stringa, prefisso fuzzy, copertura delle parole pesata, «prime parole»). Il prefisso serve per «Shes got» → «She's Got Me Hypnotized». «Prime parole» (`head`): le parole della scaletta confrontate una a una con le prime parole del titolo del file, per titoli accorciati come «Im beginner» → «I'm beginning to see the light» (0.81, verde).
   - `tokSim`: due parole con lo stesso inizio di almeno 5 lettere (≥70% della più corta) valgono 0.8 (beginner/beginning).
   - «Strumento preferito» (campo `pref`): +0.04 ai file che contengono quello strumento.
   - Testato su tutta la scaletta di esempio dell'utente (25 brani, tutti corretti).
4. **Controlla:** ogni riga ha un menu a tendina (i più simili con la percentuale, poi tutti i file), il pulsante **«Vedi»** (anche toccando il titolo) che apre l'anteprima in sovraimpressione con il titolo della scaletta, le note e il nome del file, e uno stato:
   - verde «Sicuro» (≥0.80) o «Scelto da te»;
   - giallo «Da controllare»;
   - **viola «File doppi»**: un altro file ha punteggio ≥0.58 e differisce dal migliore di meno di 0.03. Mostra l'elenco dei file con il nome completo. Sparisce con una scelta manuale o con lo strumento preferito;
   - rosso «Non trovato».
   - Le scelte manuali sono salvate in localStorage (`leggio.overrides`, chiave = titolo normalizzato → nome file).
   - **Modificare la scaletta da qui** (dopo «Modifica»): ▲ ▼ (sposta di un posto, scambiandosi anche con la riga del set), ✕ (toglie, con barra «Annulla») e linee «＋ Aggiungi qui» tra le righe (anche prima della prima e dopo l'ultima). Ogni riga ricorda la sua riga di testo (`r.line`, da `splitSetLines`): le modifiche cambiano il testo del passo 2 e poi si rifà l'abbinamento.
5. **Inizia concerto:** lettore a schermo intero, fondo nero, pdf.js. Tocco a sinistra del 40% = indietro, altrove = avanti (pagina per pagina, attraversando i brani). Ci sono slide per i separatori di set e per i brani senza spartito.
   - Tasti (pedali bluetooth): →, ↓, PagGiù, Spazio, Invio = avanti; ←, ↑, PagSu, Backspace = indietro. **Non provato con un pedale vero.** Idea in sospeso, da proporre solo se serve: funzione «Imposta pedale» che impara il tasto.
   - Pulsante «☰ Scaletta» in alto a destra (`#menuBtn`, `top: 10px + safe-area`, opacità .75; l'utente lo vede a sinistra e gli va bene). Il pannello contiene l'elenco dei brani per saltare, «Notte» (colori invertiti), «Info in basso», «Schermo intero» ed «Esci».
   - Wake lock dello schermo; la posizione viene ricordata (`leggio.pos`).
6. **Note sugli spartiti** (anteprima «Vedi» e concerto): penna (nero/rosso/blu), evidenziatore giallo, **bianchetto** (penna bianca grossa per coprire parti stampate, richiesto dall'utente), testo (con `prompt`), gomma (toglie tratti interi), annulla; 3 grandezze. Cerchio (`.ring`) che mostra la grandezza di bianchetto/gomma/evidenziatore.
   - Un canvas trasparente sopra ogni pagina (`makeLayer`, wrapper `.pg`). Il PDF non viene mai modificato. Salvate in IndexedDB (versione 2, store `notes`, `{key: nome file + '#' + pagina, items}`), coordinate in frazioni della larghezza della pagina. Le note seguono il nome del file, quindi valgono in tutte le scalette.
   - Anteprima: la Pencil scrive subito (su `touchstart` con `touchType === 'stylus'` si blocca lo scorrimento), il dito scorre; pulsante «✋ Scrivi col dito».
   - Concerto (opzione B scelta dall'utente): si scrive solo dopo «✏️ Scrivi» nel menu ☰. Mentre si scrive il tocco non gira pagina; la barra ha ◀ ▶ e «Fine». Lo `#stage` scende sotto la barra (`fitStageToBar`).
   - Modalità Notte: il filtro che inverte i colori vale anche per le note.
   - **Non provato con una Pencil vera** (solo mouse in Playwright).

## Dove sta
- **Questo repository** (`giulioso/ScalettApp`) è la versione **principale**, pubblicata con GitHub Pages: https://giulioso.github.io/ScalettApp/ (Pages va acceso dall'utente in Settings → Pages; il proxy di Claude non permette l'API di Pages).
  - Versione PWA offline: `manifest.webmanifest`, icone, `sw.js` (cache-first). pdf.js 3.11.174 **legacy** è incluso nei file (`pdf.min.js` e `pdf.worker.min.js`, caricato come `<script>`, quindi pdf.js usa il «fake worker» nel thread principale). Usa i font di sistema (Avenir Next), niente Google Fonts.
  - **A ogni aggiornamento cambiare `VERSIONE` in `sw.js`** (per esempio `leggio-v2`), altrimenti gli iPad continuano a usare la copia vecchia. **Insieme, aggiornare la scritta `#appVersion` in `index.html`** («Versione N · data», N = numero di `leggio-vN`): l'utente la usa per controllare di avere l'ultima versione. Comunicargli sempre il numero nuovo.
  - Sull'iPad l'app aggiunta alla schermata Home ha una memoria **separata** da Safari: i PDF vanno caricati dall'app.
- **Vecchia versione Artifact** su claude.ai: https://claude.ai/artifact/D2X5hpZDKXwo2Qh2sF9y4C (stesso codice, ma pdf.js e i font da CDN jsdelivr/Google). Non è più la principale. Se l'utente la usa ancora, le modifiche vanno riportate anche lì (con l'azione `read` dell'Artifact tool, poi republish).

## Come lavorare
- Fare le modifiche in `index.html` (CSS/HTML/JS tutto in un solo file), cambiare `VERSIONE` in `sw.js`, fare commit e push su `main`. Pages si aggiorna in 1–2 minuti.
- Test nel container: cdnjs/jsdelivr sono bloccati dal proxy, ma qui pdf.js è locale. Servire la cartella con `python3 -m http.server` e usare Playwright (Chromium preinstallato) con viewport iPad 820×1180. Si può provare l'offline con `context.setOffline(true)` e un reload. Per i PDF di prova si possono creare file con nomi realistici (per esempio «Rock right - Tromba in SIb.pdf»).
- Per controllare l'abbinamento: estrarre il blocco MATCH con `sed` ed eseguirlo in node con una lista di nomi di file.
- Errori già incontrati: senza la regola `[hidden]{display:none!important}` il menu restava visibile; un numero di brano letto dalla closure sbagliata nell'anteprima (va usata `const num = n`).
