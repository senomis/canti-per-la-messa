# Canti per la messa: contesto del progetto

Web app per gestire un archivio di canti (un PDF per canto, testo su più pagine + pagina nera
di chiusura) e comporre **scalette** da scaricare come un unico PDF. Usata dall'utente (admin) e
da pochi collaboratori. **Rispondere all'utente in italiano.**

- Sito: https://senomis.github.io/canti-per-la-messa/ (GitHub Pages, branch `main`, cartella root)
- Repository: https://github.com/senomis/canti-per-la-messa (pubblico: nessun segreto nel codice)
- Guida utente: `guida.html` (linkata dall'app e dalla pagina di accesso)
- Istruzioni di installazione e amministrazione: `README.md`

## Architettura

- **Sito statico senza build**: HTML + JavaScript (moduli ES) + CSS. Librerie da CDN jsDelivr:
  `@supabase/supabase-js@2`, `pdf-lib@1.17.1` (unione/creazione PDF), `pdfjs-dist@4.10.38`
  (disegno pagine, anteprima, estrazione testo, riconoscimento pagina nera).
- **Supabase** (piano gratuito): Postgres, Storage (bucket privato `songs` con i PDF), Auth
  (email + password, registrazione libera **disattivata**: utenti creati dalla dashboard).
  URL del progetto e chiave pubblica (publishable) sono in `js/config.js`: è corretto che stiano
  lì, i dati sono protetti da RLS e login. La chiave `service_role` non va mai nel codice.
- Il progetto Supabase gratuito va in pausa dopo 7 giorni di inattività (si riattiva dalla dashboard).

### File

| File | Contenuto |
|---|---|
| `index.html` | pagina dell'app (login, archivio, scaletta, dialoghi) |
| `js/app.js` | interfaccia e logica |
| `js/backend.js` | accesso ai dati: `supabaseBackend` e `demoBackend` (in memoria), stessa interfaccia |
| `js/pdf.js` | conteggio pagine, unione PDF con copertina, estrazione testo, anteprima, PDF di esempio |
| `js/config.js` | URL/chiave Supabase, `MAX_FILE_MB`, `DEMO_TAGS` (solo demo) |
| `css/style.css` | stile, chiaro/scuro automatico, responsive |
| `guida.html` | guida utente (stampabile in A4) |
| `supabase/schema.sql` | schema completo per una nuova installazione |
| `supabase/migrations/00N_*.sql` | modifiche incrementali (002, 003, 004 già applicate in produzione) |
| `serve.ps1` | server statico locale in PowerShell (porta 8080) |

### Database (tabelle `public`)

- `songs`: `id, title, tags text[], file_path, file_name, page_count, lyrics, created_at, updated_at`.
  `lyrics` = testo estratto dal PDF; `null` = non ancora indicizzato.
- `playlists`: `id, name (unico, senza distinzione maiuscole), mass_date, song_ids uuid[] (ordinati,
  ripetizioni ammesse), created_at, updated_at`.
- `tags`: `id (codice salvato nei canti), label, position`. Modificabili solo dall'admin.
- Trigger: eliminando un canto lo si toglie dalle scalette; eliminando una tipologia la si toglie dai canti.
- RLS: tutto riservato agli utenti autenticati; scrittura su `tags` solo se `public.is_admin()`.

### Ruoli

- `admin` = `raw_app_meta_data.role = 'admin'` in `auth.users` (letto dal JWT, l'utente non può
  cambiarselo). Si assegna/toglie con SQL (vedi README); vale dal successivo login.
- Gli altri utenti sono collaboratori. La gestione utenti resta nella dashboard Supabase
  (scelta esplicita dell'utente: niente sezione "Utenti" nell'app).

## Funzioni presenti

- Ricerca per titolo e, con "Cerca anche nel testo", nel testo dei canti (senza accenti/maiuscole,
  parole parziali; frammento con parole evidenziate). Filtro per tipologie (tutte / almeno una).
- Nuovo canto, modifica (titolo, tipologie, sostituzione PDF), eliminazione, apertura PDF.
- Importazione multipla con scelta per i titoli già presenti: salta / sostituisci PDF / aggiungi.
- Scalette: nome + data della messa, aggiunta con "+", riordino (trascinamento o frecce),
  salvataggio, apertura, "Duplica" (copia con data +7 giorni), eliminazione.
- PDF della scaletta: copertina facoltativa (nome, data, elenco con pagina di inizio), rimozione
  facoltativa della pagina nera finale (solo se davvero nera), anteprima a miniature, download.
- "Copia elenco": copia negli appunti nome, data ed elenco numerato dei titoli, in testo semplice.
- Solo admin: "Tipologie" (aggiungi, rinomina, riordina, elimina) e "Indicizza i testi (N)".
- `?demo` nell'indirizzo forza la modalità demo (dati di esempio in memoria, utente admin).

## Come lavorare su questo progetto

- **Ambiente Linux** (Ubuntu, dal dicembre 2026; prima era Windows): Python 3 e git, niente
  Node né PowerShell. Provare in locale con `python3 -m http.server 8080` (configurazione
  `scaletta-canti` in `.claude/launch.json`) su `http://localhost:8080/?demo`, così non si
  toccano i dati veri. `serve.ps1` resta per chi usa Windows.
- **Pubblicare** = commit + `git push origin main`; GitHub Pages aggiorna in 1–2 minuti.
- **A ogni rilascio aggiornare la versione `?v=AAAA.MM.GG`** in tutti gli indirizzi dei file locali
  (`index.html`, `guida.html`, import in `js/app.js` e `js/backend.js`): GitHub Pages fa usare
  la cache per 10 minuti e senza questo si ottiene pagina nuova con JavaScript vecchio.
- **Modifiche al database**: nuovo file in `supabase/migrations/`, aggiornare anche `schema.sql`.
  L'utente esegue l'SQL in Supabase → SQL Editor (ruolo `postgres`). **Pubblicare solo dopo la sua
  conferma**, e dirgli esplicitamente che la pubblicazione aspetta quella conferma. Si può
  verificare che una colonna/tabella esista con una GET REST anonima (`200 []` = esiste).
- Il SQL Editor spesso non mostra le righe modificate da un `update`: far verificare con una `select`.
- **Commit**: messaggi in italiano, con riga `Co-Authored-By`. Per messaggi su più righe usare
  `git commit -F <file>`.
- In alcune scritture via Bash, `\u` nelle sostituzioni di sed/perl viene interpretato:
  per modifiche precise usare lo strumento di modifica dei file.
- **Lo stile del codice**: italiano nei commenti e nei testi, funzioni piccole, nessun framework.

## Preferenze dell'utente

- Quando l'utente fa una **domanda**, rispondere e proporre, senza iniziare a modificare il codice.
- Se chiede chiarimenti o suggerimenti prima di procedere, non scrivere codice finché non risponde.
- Apprezza proposte con una raccomandazione chiara e domande numerate a cui rispondere in breve.

## In sospeso

- **Modelli di scaletta** (rimandati dall'utente). Idea: scalette salvate come modello, con canti
  fissi già inseriti; "Nuova da modello" crea una copia a cui aggiungere i canti del giorno.
  Domande ancora aperte:
  1. dove vanno i canti aggiunti: A) in fondo, da spostare a mano (consigliata per iniziare);
     B) inserimento automatico in base all'ordine delle tipologie (richiede tipologie come
     Gloria/Santo/Agnello ed esclusione di quelle "di tempo" come Natalizio o Mariano);
  2. chi può creare i modelli: solo admin o tutti;
  3. creazione con "Salva come modello" partendo da una scaletta.
