<img src="Risorse/icona.png" width="96" alt="Icona di Batterie in Barra">

# Batterie in Barra

🌐 **Sito:** https://sim40702-debug.github.io/percentuale_carica_disp/

Mini batterie per cuffie, tastiera, mouse e controller Bluetooth **direttamente sulla barra di Windows**,
a sinistra delle icone vicino all'orologio. Con un clic si apre un widget con cerchi, tempo stimato e grafico
delle ultime 24 ore.

Scritta in **C# (WPF, .NET 10)**: leggera, senza PowerShell né browser dentro.

> **English:** small Apple-style battery icons for your Bluetooth headphones, AirPods, keyboard, mouse and
> controllers (PlayStation and Xbox), **right on the Windows taskbar**. Click them for a widget with rings,
> estimated time and a 24-hour graph. The app is available in English, Italian and German
> (Settings → General → Language). Download it from the **Releases** page: it updates by itself.

## Come si vede

![Le batterie sulla barra di Windows](docs/immagini/barra.png)

Il controller ha il fulmine giallo perché è in carica.

<img src="docs/immagini/widget.png" width="340" alt="Il widget"> <img src="docs/immagini/menu.png" width="240" alt="Il menu del tasto destro">

A sinistra il **widget** (clic sulle batterie), a destra il **menu del tasto destro**.

![Le impostazioni](docs/immagini/impostazioni.png)

Le **impostazioni**, divise in Dispositivi, Aspetto, Avvisi e Generale.

![Scegli le icone](docs/immagini/icone.png)

In **Aspetto → Icone** scegli uno dei 3 disegni per cuffie, controller, mouse e tastiera, oppure carichi la tua immagine.

![Scegli la lingua](docs/immagini/lingua.png)

In **Generale → Lingua** scegli l'italiano, l'inglese o il tedesco, anche se Windows è in un'altra lingua.

## Dispositivi che legge

- **Cuffie, mouse, tastiere Bluetooth** che Windows conosce (quelli che hanno la batteria nelle Impostazioni di Windows)
- **Dispositivi Bluetooth Low Energy** con il servizio batteria standard, anche se Windows non lo mostra
- **AirPods e Beats** (dai messaggi Bluetooth di Apple)
- **Mouse e tastiere Logitech** con la chiavetta Unifying, Bolt o Lightspeed (anche in carica)
- **Controller PS4 e PS5** (Bluetooth e cavo) e **controller Xbox** (Bluetooth e chiavetta)
- **La batteria del portatile** (se vuoi, dalle Impostazioni)

Il fulmine giallo compare subito per controller, Logitech, AirPods e portatile. Per gli altri dispositivi Windows non sa
se sono in carica: l'app lo capisce quando vede la batteria salire.

## Come si usa

1. Scarica `BatterieInBarra-Setup-x.y.z.exe` dalle **Releases** e installalo
   (oppure `BatterieInBarra-x.y.z.exe`, da aprire senza installare: mettilo in una cartella fissa)
2. Le versioni nuove arrivano da sole (aggiornamento automatico)
3. **Clic** sulle batterie (o **Ctrl + Alt + B**): widget. **Tasto destro**: Aggiorna, Impostazioni, Sposta, Esci

## Come pubblicare una versione nuova

1. Scrivi le novità in cima a `docs/CHANGELOG.md`, in una sezione `## 0.5.1 — data (titolo)`.
   Se vuoi una foto nella release, metti l'immagine in `docs/immagini` e scrivi nella sezione `![descrizione](immagini/nome.png)`
2. Dal terminale:
   ```
   git pull && git add . && git commit -m "Versione 0.5.1" && git push && git tag v0.5.1 && git push origin v0.5.1
   ```
3. GitHub compila da solo e crea la release "Batterie in Barra 0.5.1" con l'exe

A ogni push GitHub controlla che il codice compili e fa partire i **test automatici**
(Actions → "Controlla che compili"). I test stanno nella cartella `Test`.

L'app installata cerca da sola le versioni nuove nelle Releases di questo repository (che quindi deve essere
**pubblico**) e si aggiorna tenendo i dati.

## I file

- `App.xaml.cs` - il cervello: legge le batterie, aggiorna barra e widget, avvisi
- `Batterie.cs` - chiede a Windows la batteria dei dispositivi Bluetooth collegati
- `Finestre.cs` - funzioni di Windows: posizione della barra, schermo intero, finestre sempre davanti
- `Impostazioni.cs` - legge e salva le impostazioni
- `Cronologia.cs` - si ricorda la batteria nel tempo (grafici e tempo stimato)
- `Statistiche.cs` - cariche del mese, durata media di una carica, salute della batteria
- `Testi.cs` - tutte le scritte in italiano, inglese e tedesco
- `AirPods.cs` - legge la batteria di AirPods e Beats dai messaggi Bluetooth di Apple
- `PlayStation.cs` - legge la batteria dei controller PS4 e PS5 dai loro dati
- `ControllerXbox.cs` - legge la batteria dei controller Xbox (funzioni di Windows per i giochi)
- `Logitech.cs` - legge mouse e tastiere Logitech (chiavetta e Bluetooth) con il loro sistema HID++
- `BatteriaBLE.cs` - legge il servizio batteria standard dei dispositivi Bluetooth Low Energy
- `docs/immagini/` - le foto di questa pagina e delle release
- `Risorse/` - l'icona dell'app (`icona.ico` per Windows, `icona.png` per le notifiche e questa pagina)
- `Avvisi.cs` - le notifiche di Windows
- `Aggiornamenti.cs` - cerca le versioni nuove su GitHub e le installa
- `Registro.cs` - il registro dell'app (avvii, aggiornamenti, errori)
- `installer.iss` - il programma di installazione (Inno Setup)
- `Test/` - i test automatici
- `Grafica.cs` - colori, tema chiaro/scuro, icone e mini batterie
- `BarraWindow` - le mini batterie sulla barra
- `WidgetWindow` - il widget con cerchi, lista e grafico
- `ImpostazioniWindow` - la finestra Impostazioni
- `AggiornamentoWindow` - la barra di avanzamento durante l'aggiornamento

Le impostazioni e la cronologia vengono salvate in `%APPDATA%\BatterieInBarra`.

## Compilare sul PC Windows (facoltativo)

Serve il .NET 10 SDK. Poi nella cartella del progetto:
```
dotnet run
```
