# MisterBook

App per allenatori e dirigenti (prima si chiamava Bordocampo): convocazione e distinta, formazione, e durante la partita cronometro, conto alla rovescia, gol, ammonizioni, espulsioni e cambi, con risultato finale, marcatori, minuti e PDF della partita.

**Lingue**: italiano e inglese. Al primo avvio l'app usa la lingua del telefono; si cambia in fondo alla Home (Italiano / English). Chi aveva già dati salvati resta in italiano finché non sceglie un'altra lingua.

È una web app (HTML + JavaScript, nessuna dipendenza): si apre in Safari e si installa sulla schermata Home, dove funziona come un'app anche senza connessione. I dati restano salvati sul telefono.

## Installazione su iPhone

1. Pubblica la cartella con GitHub Pages (Settings → Pages → branch, cartella root): l'app sarà su `https://<utente>.github.io/INFORMATICA/partita/`.
2. Apri l'indirizzo con **Safari**.
3. Tocca **Condividi** → **Aggiungi alla schermata Home**.

## Come si usa

L'app è fatta di schermate semplici con poche cose grandi da toccare, pensate per lo schermo del telefono a bordocampo. Si passa da una all'altra con le schede bianche; **‹ Indietro** in alto (o il tasto indietro di Android) torna alla schermata precedente. In fondo a ogni schermata ci sono anche **‹ Indietro** e **Avanti ›**, così dopo aver scorso la pagina non serve risalire: Avanti porta al passo successivo (nella preparazione della partita) oppure riapre la schermata da cui si è appena tornati indietro.

- **Svuota la rosa**: in Rosa → La mia squadra (o un avversario), in fondo all'elenco, toglie tutti i giocatori in una volta, con la formazione salvata. Non si usa durante una partita in corso.
- **Primo avvio guidato**: l'app chiede come la userai (allenatore/dirigente oppure genitore/tifoso), il nome della squadra (e la categoria, facoltativa) e i giocatori: scritti uno per riga o separati da virgola, letti dalla foto della distinta o caricati da file. Si può anche saltare e farlo dopo da Rosa.
- **Home**: in alto la **squadra in uso** (tocca per cambiarla), poi Nuova partita (o Riprendi la partita), Rosa, Partite giocate, Società.
- **Le mie squadre** (Home → Squadre, oppure Rosa → Le mie squadre): chi segue più squadre o più campionati ne aggiunge un'altra; ognuna ha la sua rosa, i suoi dati della società e la sua ultima formazione. Una nuova squadra eredita nome, logo, colori e testi della società, non categoria e competizione. Avversari salvati e partite giocate sono comuni a tutte. Durante una partita (in corso o in preparazione) non si cambia squadra. Per ora le squadre sono senza limite (`MAX_TEAMS` in `index.html`).
- **Nuova partita**: si sceglie come seguirla.
  - **Partita veloce**: avversario, casa o trasferta, tempi e minuti, e si va in campo. Niente convocazione né formazione: basta la rosa, e i nomi si possono scrivere anche durante la partita. La formazione si può comunque preparare dalla schermata della partita.
  - **Con convocazione e formazione** (preparazione con i passi da spuntare):
    1. **Avversario** – scelto tra le squadre salvate o scritto, in casa o in trasferta.
    2. **Quando e dove** – data, inizio gara, ritrovo (ora e luogo), impianto, competizione.
    3. **Convocazione** – la rosa con un tocco per giocatore: **Campo**, **Panchina** o **Tribuna**; in alto quanti in campo, in panchina e convocati (max 20).
    4. **Formazione** – modulo e ruoli dei titolari sul campo (toccando un titolare in un altro ruolo i due si scambiano).
    5. **Convocazione PDF** – anteprima A4 e PDF da condividere (ordine della formazione o alfabetico), con logo e testi della società.
    Poi **Inizia la partita**: tempi e minuti, e si va in campo. La convocazione dell'ultima partita viene riproposta.
- **Società**: nome, categoria, logo (resta sul dispositivo), **colori sociali** (principale e secondario, tra colori pronti o personalizzati), valori proposti per ogni partita (competizione, ritrovo, impianto) e note della convocazione (documenti, kit, puntualità, assenze, saluto).
- **Loghi e colori degli avversari**: in Rosa → Avversari → squadra. I colori vestono le maglie sul campo; nei documenti la convocazione usa i colori della società (cornice e scritte) e il PDF della partita mostra l'intestazione nel colore sociale e i loghi delle due squadre accanto al risultato. Un colore troppo chiaro viene scurito per le scritte.
- Il file **rosa.json** dell'app Convocazioni si carica in Rosa → Salva e carica: rosa e predefiniti entrano in MisterBook.
- **Partita**: tabellone con minuto, conto alla rovescia e risultato (il pallone accanto al nome registra un gol con un tocco), Avvia/Pausa e Fine tempo, poi le schede **Formazione, Gol, Cartellini, Sostituzioni** e in basso **Cronaca, Diretta, Cronometro**.
- **Procedure guidate** per Gol, Cartellini e Sostituzioni: una domanda per schermata, con il passo in corso e una riga di aiuto. Il minuto è quello del primo tocco (si può correggere nel riepilogo).
  - **Gol**: squadra (il gol è già registrato) → su azione, rigore o autogol → chi ha segnato → riepilogo.
  - **Cartellini**: squadra → giallo o rosso → giocatore → conferma.
  - **Sostituzioni**: squadra → **chi esce** (sul campo o nell'elenco) → **chi entra** (dalla panchina) → conferma.
  - Nella prima schermata di ognuna c'è l'elenco di quelli già inseriti, con **Elimina** per togliere un errore e il tocco per correggerlo.
- **Finale**: risultato con marcatori e le schede Cronaca, PDF della partita, Formazioni, Correggi il risultato, Condividi il risultato.
- **Cronaca e PDF della partita**: nella Cronaca (durante la partita o a partita finita) rivedi tutti gli eventi; toccandone uno lo correggi o lo elimini, e a partita finita puoi aggiungerne uno dimenticato. **Crea e condividi il PDF** produce la cronaca della partita (logo e società, data, competizione, impianto, risultato con parziali e marcatori, tabella minuto per minuto con gol, cartellini e cambi, formazioni con panchina) da mandare o stampare.


- **Rosa**: nella scheda **La mia squadra** inserisci il nome della squadra e i giocatori (anche più nomi insieme separati da virgola). Nella scheda **Avversari** crei una rosa per ogni squadra avversaria: viene proposta in automatico quando giochi contro una squadra con lo stesso nome.
- **Leggere la distinta**: nella rosa di una squadra tocca **Leggi dalla distinta** e fotografa la distinta di gara (modello FIGC-LND), oppure incolla il testo copiato dalla foto con Testo attivo (iPhone) o Google Lens (Android). L'app ricava numero, cognome e nome dei giocatori e ignora date di nascita, matricole, documenti, dirigenti e allenatori; prima di aggiungerli alla rosa li mostri per controllarli e correggerli. La foto viene letta sul telefono con Tesseract e non viene inviata a nessuno; la prima volta serve la connessione per scaricare la lettura (alcuni MB).
- **Staff (mister e dirigente)**: in Rosa → **Staff** (o dalla partita in preparazione, **Invia allo staff**) si manda su WhatsApp un file (MisterBook … .json) con la rosa, la rosa e la formazione, oppure tutta la partita in preparazione (avversario, data, ritrovo, convocati, formazione). La formazione (e la partita) porta con sé la rosa: chi la riceve **non deve caricare prima la rosa**, perché la sua viene **sostituita** da quella ricevuta (stesso ordine; i nomi scritti diversamente vengono corretti anche nella formazione salvata, chi non c'è più esce da formazione e panchina). Nel riepilogo può scegliere invece **Aggiungi e confronta**: giocatori uguali, nuovi da aggiungere, scritti in modo diverso (sceglie quale versione tenere) e quelli che ha solo lui (da togliere solo se lo sceglie). Una rosa mandata da sola parte da Aggiungi e confronta. Chi ha più squadre sceglie per quale squadra riceve (proposta quella con lo stesso nome, oppure una nuova); su un telefono appena installato la squadra viene creata da sola. Su Android si tocca il file in WhatsApp e si sceglie MisterBook: si apre il riepilogo. Su iPhone si salva il file in File e lo si sceglie in Rosa → Staff → Ricevi dallo staff. Il file contiene anche un link di riserva da incollare nella stessa schermata. I dati non passano da nessun server.
- **Ruoli dei giocatori**: in Rosa → **Ruoli** ci sono Portiere, Difensore, Centrocampista e Attaccante; se ne aggiungono altri (es. Terzino, Ala), si rinominano scrivendoci sopra o si eliminano. Si assegnano dal ruolo (**Giocatori**: un tocco per giocatore) o dalla scheda del giocatore (tocca il nome nella rosa: numero, nome e ruoli). Un giocatore può avere più ruoli. I ruoli sono comuni a tutte le squadre, a chi vanno è di ogni squadra.
- **Convocazione con i ruoli**: in alto restano sempre visibili in campo, panchina e convocati, con i filtri per ruolo (facoltativi: Tutti, un ruolo, Senza ruolo).
- **Ordine dei giocatori**: A–Z (predefinito) o per numero di maglia, scelto con un tocco e uguale in rosa, convocazione, panchina e negli elenchi di cambi, gol e cartellini. Il PDF della convocazione è in ordine alfabetico, oppure per maglia (con il numero) o per ruolo.
- **Testi del foglio di convocazione**: titolo, scritta prima della categoria (es. «CATEGORIA», anche vuota) e categoria si cambiano in Società per tutte le partite, o nel passo del PDF solo per quella partita.
- **Formazione più libera**: da 5 a 11 giocatori in campo, più moduli e un modulo scritto a mano (es. 4-1-4-1). Toccando un posto sul campo l'elenco mostra subito i giocatori di quel ruolo.
- **Salvare e caricare le rose**: in Rosa, nel riquadro **Salva e carica**, salvi la rosa aperta in un file col nome della squadra (es. «Rosa Aurora.json», con i ruoli) oppure tutte le rose insieme. **Carica rose da file** sostituisce la rosa attuale con quella del file (e gli avversari con lo stesso nome): prima l'app avvisa cosa si perde e propone **Esporta prima**. Con più squadre, un file di un'altra delle mie squadre (stesso nome) va nella sua rosa. Su iPhone il file si salva in File, su Android tramite la condivisione (Drive, File…), sul PC nella cartella Download. Si può caricare anche un file di testo con un nome per riga.

- **Avvia / Pausa / Riprendi**: il cronometro mostra il minuto di gioco (es. 2° tempo parte da 45:00), sotto c'è quanto manca alla fine del tempo. Allo scadere parte il recupero (+mm:ss) e suona un fischio. I pulsanti ±10″ e ±1′ correggono il cronometro.
- **Gol**: tocca il pallone sotto il nome della squadra. Il minuto viene registrato subito; poi, se vuoi, scegli il marcatore dalla lista o scrivi un nome nuovo, e il tipo (su azione, rigore, autogol). Puoi anche chiudere senza dettagli.
- **Cartellini**: tocca il cartellino giallo o rosso sotto la squadra. Il secondo giallo allo stesso giocatore viene segnato come espulsione.
- **Formazioni**: nella schermata della partita, nel riquadro **Formazioni**, scegli la squadra (la tua o l'avversaria) e tocca **Prepara la formazione**. Scegli quanti giocano (5, 7, 8, 9 o 11) e il modulo, poi tocca un ruolo sul campo e il giocatore. Chi metti in campo sparisce dall'elenco; se lo togli dal campo torna in panchina. Sotto il campo scegli chi è in **panchina** (a disposizione) e chi non è convocato. Per l'avversario puoi scrivere tutti i nomi insieme, separati da virgola: rosa e formazione dell'avversario vengono ricordate e riproposte la volta che lo incontri di nuovo. Le formazioni si aggiornano con cambi, gol e cartellini e compaiono anche nella diretta.
- **Scegliere i giocatori negli eventi**: in gol, cartellini e cambi compaiono sempre i nomi della rosa della squadra, divisi in gruppi (in campo, panchina, altri della rosa); con la formazione pronta puoi anche toccare il giocatore sul campo. La ricerca filtra i nomi; se cerchi un nome che non c'è compare il pulsante «Aggiungi … alla rosa». Se la rosa della squadra è vuota, il foglio offre di inserirla subito.
- **Cambi**: tocca il pulsante con le due frecce sotto la squadra. Il minuto viene registrato subito; poi scegli chi entra e chi esce dalla lista o scrivi un nome nuovo. I cambi compaiono nella cronaca, nel risultato finale e nella diretta.
- **Fine tempo / Fine partita**: a fine partita vedi il risultato con parziali, marcatori e minuti, ammoniti ed espulsi. Puoi copiarlo o condividerlo (WhatsApp, ecc.).
- **Note al minuto (per il video)**: nella schermata della partita tocca **Nota**: il minuto di gioco viene segnato subito, insieme all'ora esatta del telefono. Poi, se vuoi, tocca un'etichetta (Da rivedere, Occasione, Errore, Fallo, Calcio piazzato…), scrivi due parole e scegli la squadra. Le note compaiono nella Cronaca (con l'elenco **Note per il video**, da condividere) e nel PDF della partita, ma non nella diretta per i genitori. Con l'ora di inizio della registrazione si ritrova subito il momento nel video. A partita finita si aggiungono da **Correggi il risultato**.
- **Correggere**: ogni evento si corregge toccandolo nella cronaca, anche a partita finita: giocatore, tipo, minuto (si può scrivere, es. 38 o 45+2), squadra (pulsante «Assegna a …») oppure Elimina. Nel riepilogo di una partita finita, **Correggi il risultato** aggiunge gol, ammonizioni, espulsioni e cambi dimenticati.
- **Diretta per i genitori**: nella schermata della partita tocca **Crea link della diretta** e manda il link nel gruppo della squadra. Chi lo apre vede risultato, minuto, marcatori e cartellini aggiornati in tempo reale, senza installare niente (pagina `diretta.html`).

## Come funziona la diretta

L'app pubblica lo stato della partita su [ntfy.sh](https://ntfy.sh), un servizio gratuito di messaggi che non richiede account, in un canale con un nome casuale lungo e difficile da indovinare. La pagina `diretta.html` legge quel canale in tempo reale. ntfy.sh conserva i messaggi per 12 ore, poi il link smette di funzionare.

Chi conosce il link può vedere la partita, compresi i nomi dei giocatori: condividilo solo nel gruppo della squadra. Se il campo non ha segnale, l'app riprova da sola e la partita resta comunque salvata sul telefono.

## Android

L'app Android è in [`../android-app`](../android-app).
