# CHANGELOG — Batterie in Barra

Formato delle versioni: MAGGIORE.MINORE.CORREZIONE (la versione viene dal tag, es. v0.5.0).
La sezione della versione diventa la descrizione della release su GitHub.
Per mettere una foto nella release scrivi nella sezione `![descrizione](immagini/nome.png)` (le foto stanno in `docs/immagini`):
nella release compaiono solo le foto scritte lì.

## 0.5.3 — 16/12/2026 (barra a scomparsa)
- **Barra delle applicazioni a scomparsa sistemata**: se in Windows hai scelto "Nascondi automaticamente la barra
  delle applicazioni", quando la barra si nascondeva le batterie restavano sospese sopra le finestre.
  Adesso spariscono insieme alla barra e ricompaiono quando la barra torna su.
- Con la barra a scomparsa la posizione viene controllata più spesso, così le batterie seguono la barra senza ritardo.

**English**
- **Auto-hide taskbar fixed**: if you turned on "Automatically hide the taskbar" in Windows, the batteries stayed
  floating over your windows when the taskbar hid. Now they hide together with the taskbar and come back when it shows up.
- With the auto-hide taskbar the position is checked more often, so the batteries follow the taskbar without delay.

## 0.5.2 — 16/12/2026 (parte sempre all'accensione del PC)
- **All'accensione del PC l'app a volte non funzionava**: se il Bluetooth di Windows non era ancora pronto,
  la lettura delle batterie poteva restare ferma per sempre. Adesso dopo 90 secondi riprova da sola.
- Appena acceso il PC, i dispositivi Bluetooth Low Energy che non rispondono vengono riprovati ogni 30 secondi
  (prima si aspettavano 10 minuti).
- Se all'accensione il file delle impostazioni è bloccato per un attimo (antivirus, OneDrive...), l'app parte lo stesso.

**English**
- **Sometimes the app didn't work after turning on the PC**: if Windows Bluetooth wasn't ready yet, the battery
  reading could get stuck forever. Now it retries by itself after 90 seconds.
- Right after starting the PC, Bluetooth Low Energy devices that don't answer are retried every 30 seconds
  (before it waited 10 minutes).
- If the settings file is briefly locked at startup (antivirus, OneDrive...), the app starts anyway.

## 0.5.1 — 16/12/2026 (correzioni)
- **Logitech più affidabile**: con la chiavetta, se uno dei posti (1-6) era vuoto la lettura poteva bloccarsi
  per sempre e la batteria non si aggiornava più. Adesso ogni domanda ha un tempo massimo e una lettura bloccata
  riparte da sola dopo 3 minuti.
- **Fulmine anche in Bluetooth**: per i Logitech collegati in Bluetooth la batteria la dava Windows e il fulmine
  non compariva; adesso l'app usa anche lo stato di carica letto dal dispositivo.
- Le Impostazioni non si chiudono più con un errore se il file delle impostazioni è un po' rovinato.

**English**
- **More reliable Logitech**: with the receiver, an empty slot (1-6) could block the reading forever and the battery
  stopped updating. Now every request has a time limit and a stuck reading restarts by itself after 3 minutes.
- **Charging bolt over Bluetooth too**: for Logitech devices connected over Bluetooth the battery came from Windows
  and the bolt didn't show; now the app also uses the charging state read from the device.
- The Settings no longer close with an error if the settings file is slightly damaged.

## 0.5.0 — 24/11/2026 (Logitech e avvisi per ogni dispositivo)
- **Mouse e tastiere Logitech**: con la chiavetta Unifying, Bolt o Lightspeed (e in Bluetooth) adesso l'app legge
  la batteria e sa se sono in carica, quindi il fulmine compare subito. Riconosce anche se è un mouse o una tastiera.
- **Avviso per ogni dispositivo**: in Avvisi → Per ogni dispositivo scegli sotto che percentuale avvisarti
  (10, 20, 30%), "Come gli altri" oppure "Mai".
- **Custodia AirPods scarica**: un avviso nuovo quando la custodia scende sotto la soglia.
- **Tutto si può spegnere**: in Dispositivi ci sono gli interruttori per Logitech, servizio batteria Bluetooth e AirPods;
  in Avvisi quello per la custodia.

![Dispositivi](immagini/dispositivi.png)

![Avvisi](immagini/avvisi.png)

**English**
- **Logitech mice and keyboards**: with the Unifying, Bolt or Lightspeed receiver (and over Bluetooth) the app now reads
  the battery and knows when they are charging, so the bolt shows up right away.
- **Warning for each device**: in Notifications → For each device choose below which percentage to warn you
  (10, 20, 30%), "Like the others" or "Never".
- **AirPods case low**: a new warning when the case drops below the threshold.
- **Everything can be turned off**: switches for Logitech, Bluetooth battery service and AirPods in Devices,
  and for the case warning in Notifications.

## 0.4.1 — 23/11/2026 (scegli la lingua)
- **Scegli la lingua dell'app**: in Impostazioni → Generale → Lingua puoi mettere Italiano, English o Deutsch,
  anche se Windows è in un'altra lingua. "Automatica" usa la lingua di Windows, come prima.
- Quando cambi lingua l'app chiede di riavviarsi e riapre da sola le Impostazioni.

![Scegli la lingua](immagini/lingua.png)

**English**
- **Choose the app language**: in Settings → General → Language you can pick Italiano, English or Deutsch,
  even if Windows uses another language. "Automatic" uses the Windows language, as before.
- When you change language the app asks to restart and opens the Settings again by itself.

## 0.4.0 — 23/11/2026 (scegli le tue icone)
- **Scegli le icone**: in Impostazioni → Aspetto → Icone ci sono 3 disegni per cuffie, controller, mouse e tastiera
  (a linee, pieni o con più dettagli). Clicchi quello che ti piace e cambia subito sulla barra e nel widget.
- **Carica la tua icona**: con "Carica…" puoi usare una tua immagine PNG (quadrata, meglio bianca su sfondo trasparente).
  Per tornare a un disegno basta cliccarlo.
- Le cuffie adesso partono con il disegno **pieno**, che si vede meglio da piccolo.
- "Ripristina impostazioni" toglie anche le icone caricate.
- Foto della pagina e delle release aggiornate.

## 0.3.9 — 23/11/2026 (icona delle cuffie nuova)
- **Icona delle cuffie rifatta**, con i padiglioni più morbidi: si vede meglio sulla barra e nel widget.

## 0.3.8 — 23/11/2026 (molti più dispositivi e AirPods sistemate)
- **Molti più dispositivi Bluetooth**: adesso l'app legge anche il "servizio batteria" standard dei dispositivi
  Bluetooth Low Energy (mouse, tastiere, cuffie, penne, smartwatch...) quando Windows non lo mostra.
- **Controller Xbox** (Bluetooth o chiavetta): batteria e fulmine quando sono in carica.
- **AirPods e Beats sistemate**: prima a volte non comparivano mai. L'app scartava i messaggi se il PC era un po'
  lontano (segnale sotto -70), e se il Bluetooth veniva spento e riacceso (o il PC andava in sospensione) smetteva
  di ascoltare. Adesso accetta segnali più deboli, riparte da sola e tiene la lettura per 5 minuti.
- Le Informazioni per il supporto adesso dicono quanti messaggi delle AirPods arrivano, il segnale,
  quali dispositivi hanno il servizio batteria e i controller Xbox trovati.
- **Icona nuova per gli auricolari** (AirPods, Galaxy Buds...), diversa da quella delle cuffie.
- Foto della pagina e delle release aggiornate.

## 0.3.7 — 20/11/2026 (fulmine più veloce)
- **Il fulmine compare prima** per cuffie, mouse e tastiere: bastano 2 punti in più invece di 3.
  Se il dispositivo sale dell'1% al minuto, il fulmine compare dopo circa 2 minuti di carica (prima erano 5-11).
- Ricorda: per questi dispositivi Windows non sa se sono in carica, quindi l'app lo capisce solo vedendo salire
  la batteria. Se le cuffie si spengono mentre caricano, o Windows non aggiorna la percentuale, il fulmine non può comparire.

## 0.3.6 — 18/11/2026 (spegnimento del PC sistemato)
- **Il PC si spegne senza problemi**: prima, spegnendo il computer, a volte l'app mostrava una finestra di errore
  (il Bluetooth si stava già fermando) e Windows aspettava che la chiudessi prima di spegnersi.
  Adesso, quando Windows si spegne, l'app si ferma subito e in silenzio.
- Gli errori dei lavori in sottofondo vengono scritti nel registro invece di far chiudere l'app.

## 0.3.5 — 18/11/2026 (foto nella descrizione)
- **Foto nella pagina del progetto e nelle release**: la barra con le batterie, il widget, il menu e le impostazioni,
  così si vede subito com'è l'app.

## 0.3.3 — 18/11/2026 (menu spostato e fulmine più affidabile)
- **Il menu del tasto destro si apre più a sinistra**, fuori dalla zona delle notifiche di Windows:
  prima, se c'era una notifica, copriva il menu e non potevi cliccare "Impostazioni".
- **Fulmine più affidabile per cuffie, mouse e tastiere**: molte cuffie mandano la batteria a scatti di 10%,
  quindi il fulmine adesso resta acceso per un'ora dall'ultima salita (prima 20 minuti) e non si spegne tra uno scatto e l'altro.
- Quando l'app nota che un dispositivo sta caricando lo scrive nel registro (Informazioni per il supporto).

## 0.3.2 — 17/11/2026 (impostazioni a categorie e menu nuovo)
- **Impostazioni divise in 4 categorie**: Dispositivi, Aspetto, Avvisi e Generale. A sinistra scegli la categoria
  e a destra vedi solo quella, senza dover scorrere tutto. La finestra è più larga e meno alta.
- **Menu del tasto destro nuovo**: arrotondato come in Windows 11, con un'icona per ogni voce, chiaro o scuro
  come Windows. "Esci" è rosso e, quando c'è una versione nuova, la voce per aggiornare è verde in cima.

## 0.3.1 — 16/11/2026 (fulmine quando carica)
- **Fulmine nella batteria quando un dispositivo è in carica**: la batteria diventa verde
  con un fulmine giallo in mezzo, sulla barra e nel widget. Nel widget c'è scritto "In carica".
- Controller PS4/PS5, AirPods e batteria del PC dicono loro se sono in carica, quindi il fulmine compare subito.
  Per gli altri (cuffie, mouse, tastiere) Windows non lo sa: il fulmine compare quando la batteria sale di
  qualche punto e sparisce se smette di salire per 20 minuti.
- **L'icona dell'app adesso c'è davvero** (nella 0.3.0 erano arrivati solo i file dell'icona, non il codice che la usa):
  file dell'app, menu Start, installer, finestre e notifiche.

## 0.3.0 — 16/11/2026 (icona nuova)
- **L'app ha la sua icona**: tre mini batterie (verde, gialla, rossa) su sfondo blu.
  La vedi sul file dell'app, nel menu Start, nell'installer, nelle finestre e nelle notifiche.
- A 16 pixel (dove c'è poco spazio) l'icona è semplificata, così si capisce lo stesso.

## 0.2.9 — 16/11/2026 (controller PlayStation)
- **Controller PS4 (DualShock 4) e PS5 (DualSense)**: adesso compaiono anche loro, via Bluetooth e col cavo.
  Windows non conosce la loro batteria, quindi l'app la legge direttamente dai dati del controller (come fanno
  DS4Windows e Steam). Il PS4 va a scatti di circa 12% (il controller la manda così).
- Se il controller non compare: Impostazioni → Dati → Informazioni per il supporto → Copia, e manda il testo
  (c'è una parte "Controller PlayStation" con quello che l'app riceve).

## 0.2.8 — 16/11/2026 (barra di avanzamento per gli aggiornamenti)
- **Barra di avanzamento**: quando aggiorni l'app compare una finestrella con la barra, quanti MB sono stati
  scaricati (es. "24,5 MB di 61,2 MB · 40%") e il pulsante **Annulla**. Alla fine scrive "Installo e riavvio
  l'app…" e riparte da sola, con i tuoi dati.
- Se annulli (o chiudi la finestrella), non succede niente: l'app resta com'è e il file a metà viene cancellato.

## 0.2.7 — 16/11/2026 (installer e test automatici)
- **Installer**: oltre a `BatterieInBarra-0.2.7.exe` (da aprire così com'è) c'è anche
  `BatterieInBarra-Setup-0.2.7.exe`, che installa l'app come un programma normale: niente permessi da
  amministratore, menu Start, lista "App installate" di Windows e disinstallazione che toglie anche dati e avvio
  con Windows. L'aggiornamento automatico funziona in tutti e due i casi.
- **Test automatici**: a ogni modifica GitHub controlla da solo i calcoli dell'app (tempo stimato, durata delle
  cariche, salute della batteria, lettura delle AirPods, Non disturbare, colori, versioni). Se un test fallisce,
  la release non esce.
- "Elimina l'app dal PC" usa il disinstallatore, se l'app è stata installata con l'installer.

**Quale scaricare?** Se è la prima volta: `BatterieInBarra-Setup-0.2.7.exe`. Se hai già l'app, si aggiorna da sola.

## 0.2.6 — 16/11/2026 (custodia AirPods, Non disturbare, scorciatoia, notifiche cliccabili)
- **Custodia delle AirPods**: nel widget, sotto le AirPods, compare anche la batteria della custodia (quando le
  AirPods la mandano, cioè con la custodia aperta e vicina).
- **Non disturbare**: niente avvisi di notte (scegli tu dalle 22, 23 o 00 fino alle 6, 7 o 8) e mentre giochi o
  guardi un video a schermo intero. Gli avvisi non si perdono: arrivano appena finisce il silenzio. Il promemoria
  serale arriva comunque all'ora che hai scelto (ma non durante un gioco).
- **Scorciatoia Ctrl + Alt + B**: apre e chiude il widget dalla tastiera (si può spegnere nelle Impostazioni).
- **Notifiche cliccabili**: cliccando un avviso (batteria scarica, carica completa...) si apre il widget su quel
  dispositivo.
- **Aggiornamento di riserva**: se l'aggiornamento automatico non riesce, l'app propone di aprire la pagina della
  release per scaricarla a mano. Da qualsiasi versione C# si passa sempre direttamente all'ultima, tenendo i dati.

## 0.2.5 — 16/11/2026 (mouse ritrovato, aggiornamento più sicuro, supporto)
- **Mouse e dispositivi che non comparivano**: su alcuni PC la ricerca nuova non trovava la batteria di qualche
  dispositivo (es. il mouse) che la prima versione invece vedeva. Adesso, solo se manca qualcuno, l'app usa come
  riserva il metodo della prima versione (al massimo ogni 2 minuti, così resta leggera).
- **Ricerca dei dispositivi collegati più sicura**: si cercano in due modi diversi (se uno non funziona, c'è l'altro).
- **Aggiornamento automatico più sicuro**: prima l'app cambiava il proprio file mentre era ancora accesa, e su
  alcuni PC si chiudeva senza ripartire. Adesso scarica la versione nuova, si chiude, e solo dopo un piccolo script
  la mette al suo posto (stesso nome, stessa cartella) e la riavvia.
- **Registro degli errori**: se qualcosa va storto l'app non si chiude più in silenzio, mostra un messaggio e lo
  scrive nel registro.
- **Informazioni per il supporto** (Impostazioni → Dati → Copia): copia cosa vede l'app (dispositivi, batterie,
  registro), da mandare se un dispositivo non compare.

**Se hai la 0.2.3 o la 0.2.4 e l'aggiornamento automatico si chiude senza ripartire**: scarica una volta
`BatterieInBarra-0.2.5.exe` qui sotto e aprilo (le impostazioni restano). Dalla 0.2.5 in poi l'aggiornamento
usa il metodo nuovo.

## 0.2.4 — 16/11/2026 (AirPods e Impostazioni più facili)
- **AirPods e cuffie Beats**: adesso compaiono anche loro. Windows non conosce la loro batteria, quindi l'app la
  legge dai messaggi Bluetooth che mandano le AirPods (come le app apposta per AirPods). La percentuale va a scatti
  di 10% ed è quella dell'auricolare più scarico. Se è appena partita, aspetta fino a un minuto.
- **Impostazioni più facili da trovare**: se l'app è già aperta e riapri `BatterieInBarra.exe`, si aprono le
  Impostazioni. Alla prima apertura un avviso spiega dove cliccare (clic = widget, tasto destro = menu).

## 0.2.3 — 16/11/2026 (statistiche, colori, promemoria e lingue)
- **Colori personalizzati**: batterie a colori oppure **bianche come su Apple** (rosse solo quando sono scariche).
  Scegli tu sotto quale % diventano gialle (30/40/50%) e rosse (10/15/20%).
- **Ordine dei dispositivi**: nelle Impostazioni, con le frecce ▲▼, decidi chi sta a sinistra e chi a destra.
- **Promemoria serale**: alle 21, 22 o 23 (scegli tu), se un dispositivo è sotto il 30% ti ricorda di caricarlo
  per domani.
- **Grafico di 7 giorni** oltre a quello di 24 ore: si sceglie in alto a destra nel widget.
- **Statistiche** nel widget: quanto dura in media una carica e quante volte l'hai caricato questo mese.
- **Salute della batteria**: se un dispositivo si scarica molto più in fretta di prima, ti avvisa che la batteria
  potrebbe essere vecchia.
- **Batteria del PC** nel widget, solo sui portatili (l'app lo capisce da sola; sui PC fissi l'opzione è spenta).
- **Inglese e tedesco**, oltre all'italiano, scelti in automatico dalla lingua di Windows.

## 0.2.0 — 16/11/2026 (riscritta in C#, molto più leggera)
- **Riscritta in C# (WPF)** al posto di Electron: usa molta meno memoria e parte più in fretta.
- **Niente più PowerShell**: le batterie e la posizione della barra si leggono direttamente da Windows, senza
  aprire programmi in sottofondo.
- **Un solo file .exe**: niente installazione, lo apri e parte. Mettilo in una cartella fissa (es. Documenti)
  se usi "Avvia con Windows".
- **Aggiornamento automatico**: ogni 6 ore cerca su GitHub una versione nuova. Se c'è, arriva un avviso e con
  tasto destro → "Aggiorna alla versione…" (o dalle Impostazioni) la scarica, sostituisce quella vecchia e riparte.
  **I tuoi dati restano.**
- **Sezione Dati** nelle Impostazioni: quanto spazio occupano i dati raccolti e il programma, apri la cartella,
  cancella la cronologia, ripristina le impostazioni oppure **elimina l'app dal PC** (dati, avvio con Windows e
  programma).
- Tutto il resto è come prima: mini batterie sulla barra, widget con tempo stimato e grafico, impostazioni,
  avvisi e animazioni.
- Le impostazioni ora si salvano in `%APPDATA%\BatterieInBarra`: nomi e dispositivi nascosti vanno rifatti una volta.

**Come si usa**: scarica `BatterieInBarra-0.2.0.exe` qui sotto e aprilo. Se Windows mostra "Windows ha protetto
il PC", clicca "Ulteriori informazioni" e poi "Esegui comunque". Se avevi installato la 0.1.x, disinstallala da
Impostazioni → App.

## 0.1.2 — 16/11/2026 (prima versione)
- **Mini batterie sulla barra di Windows**, a sinistra delle icone vicino all'orologio, con icona, percentuale e
  colore (verde, giallo, rosso).
- **Solo i dispositivi Bluetooth collegati**: quelli spenti non compaiono più.
- **Widget** con un clic: cerchi, lista con il **tempo stimato** e **grafico delle ultime 24 ore**.
- **Impostazioni** (tasto destro → Impostazioni…): nomi personalizzati, dispositivi nascosti dalla barra, solo
  batteria senza percentuale, animazioni, avviso al 10/20/30%, avviso di carica completa, avvio con Windows.
- **Si nasconde da sola** con giochi e video a schermo intero.
