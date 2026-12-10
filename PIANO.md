# py-PenPack – analisi del winPenPack Net Menu 2.9.71 e piano di lavoro

Bozza dell'8/12/2026, da discutere. Aggiornata il 10/12/2026: tutte le decisioni sono prese, vedi §4 e §8.

Fonti analizzate (in `C:\X-Software\A\winPenPack\Downloads\pyPP`):
`wpp_menu_net_2.9.71_source.7z` (sorgenti) e `wpp_menu_net_2.9.71.zip` (binario,
lingue, XML di esempio, ReadMe e licenza).

---

## 1. Cos'è l'originale

| Voce | Valore |
|---|---|
| Nome | winPenPack Net Menù 2.9.71.2372 (01/02/2018) |
| Autore | Roberto Bragaglia (lordjim60), winPenPack Development Team |
| Tecnologia | VB.NET, WinForms, .NET Framework 2.0 |
| Dipendenze | ICSharpCode.SharpZipLib (zip), Interop.IWshRuntimeLibrary (collegamenti), System.Runtime.Remoting (processo elevato) |
| Dimensione | ~22.000 righe di codice, 13 finestre, ~70 immagini |
| Lingue | italiano, inglese, spagnolo, svedese (`Lang\winPenPack.<xx>.ini`) |
| Istanze | più istanze ammesse, ma una sola per cartella (lock sul percorso) |

Su Windows 11 il binario originale richiede .NET Framework 3.5 (che include il 2.0),
non installato di default.

## 2. Licenza e nomi – punti delicati

- **Sorgenti GPL v3 o successiva** (intestazione di ogni file `.vb`), non v2 come
  X-Launcher. Quindi py-PenPack sarà **GPL v3+**, mentre py-Launcher resta GPL v2.
- Il *winPenPack License Agreement* (§3, §6) conferma la GPL per il menu e chiede, per le
  opere derivate:
  - di **non usare il nome winPenPack né nomi simili** che possano confondersi
    (esempi citati: "win-PenPack", "winPenPak");
  - di mantenere **inalterati i copyright originali**, anche in splash screen e About,
    aggiungendo dopo il nostro con la data delle modifiche;
  - di indicare chiaramente che è un'opera derivata e di fornire i sorgenti.
- **Deciso il 10/12 (§8.1) – nome:** "py-PenPack" è già in uso (SourceForge, documentazione), ma
  qualcuno potrebbe ritenerlo "simile" a winPenPack. Opzioni:
  1. tenerlo, con la nota "non è un prodotto ufficiale winPenPack" (già presente);
  2. chiedere un'autorizzazione scritta al team winPenPack;
  3. rinominare il progetto.
- **Grafica:** splash, logo e `IMG_WPP.png` sono marchi winPenPack, da sostituire.
  Le icone `IMG_*.png` sembrano di un set di terze parti (forse FamFamFam Silk,
  CC-BY 2.5): da verificare. Se non è chiaro, conviene usare un set libero
  (es. Fluent UI System Icons, licenza MIT), più in linea con Windows 11.

## 3. Dati e compatibilità

### Cartelle (da `Globals.vb`)

```
<radice>\winPenPackNet.exe
<radice>\winPenPack\Backups\winpenpack_launcher\   backup giornalieri del menu
<radice>\winPenPack\Bin\                           programmi
<radice>\winPenPack\Cache\winpenpack_launcher\     cache icone
<radice>\winPenPack\Documents\  Downloads\  Lib\
<radice>\winPenPack\User\winpenpack_launcher\      winpenpack.xml, winPenPack.ini, upgrades.ini,
                                                   Lang\, FolderIcons\, winpenpack_<xx>.xml (modelli)
<radice>\winPenPack\XDrive\                        X-*.exe, X-*.ini, X-Launcher.cfg
```

Per ogni programma possono esistere anche `wppConfig.ini`, `wpp_property.ini` e
`wpp_description.txt`.

### Menu (`winpenpack.xml`)

- `<start>` contiene `<files name="…">` (categorie, annidabili), `<file name="…">`
  (voci) e `<Separator/>`.
- Ogni voce ha:
  - `path`, `parameters`, `WorkingDir`, `icon`, `description`;
  - `Autorun` (mai / all'avvio / all'avvio se non attivo / alla chiusura),
    `WindowState`, `ActionOnExe` (predefinita / esegui / nascondi menu / chiudi menu);
  - `AsAdmin`, `HotKey` + `HotKeyModifier` + `HotKeyCode`;
  - `SendTo`, `ShortcutDesktop`, `AssociationsPriority`;
  - `DontInsertMRU`, `HideSoftwareMenu`, `IgnoreUpgradesAlert`, `GroupSoftware`.
- Dalla 2.7 le opzioni e gli MRU stanno in `winPenPack.ini` (sezioni `Option`, `MRU`,
  `Debug`, `mailto`, `http`, `ftp`). Il vecchio blocco `<Option>` nell'XML viene ancora
  letto.
- Al primo avvio, se manca `winpenpack.xml`, il menu chiede la lingua e copia il
  modello `winpenpack_<xx>.xml`.

### Nomi di cartelle e file (deciso il 10/12, §8.2)

La regola già decisa è "winPenPack diventa py-PenPack, tranne nei crediti". Proposta:

- cartella `py-PenPack\`, menu `py-PenPack\User\py-penpack_launcher\py-penpack.xml`,
  `py-PenPack.ini`;
- **stesso formato XML e INI** dell'originale;
- importazione automatica, se presente, di una cartella `winPenPack\` esistente
  (stesso principio di py-Launcher: `py-` prioritario, `X-` accettato);
- riconoscimento sia di `py-*.ini`/`py-*.exe` sia di `X-*.ini`/`X-*.exe`
  (già deciso).

py-Launcher legge già sia `py-Launcher.cfg` sia `X-Launcher.cfg`, quindi i launcher
installati in `XDrive` funzionano come in winPenPack.

## 4. Inventario funzioni e proposta

Legenda: ✅ come l'originale · 🔧 da adattare · ⛔ disattivata con messaggio e commento
nel sorgente (regola già decisa per i server morti).

| Area | Funzione originale | Proposta |
|---|---|---|
| Menu | Albero di categorie, programmi, gruppi di programmi, cartelle, separatori; drag&drop (anche da Explorer), taglia/copia/incolla, ordina, sposta | ✅ |
| Avvio | Parametri, cartella di lavoro, stato finestra, azione dopo l'avvio, `$cmd.exe` = cerca nel PATH | ✅ |
| Avvio | Esegui come amministratore | ✅ con `ShellExecute "runas"` |
| Avvio | "Elevazione globale": un processo elevato fa da server (.NET Remoting) e chiede l'UAC una volta sola | 🔧 **Deciso (10/12):** copia admin di supporto con named pipe, solo per lo stesso utente, solo percorsi presenti nel menu, si chiude con il menu |
| Avvio | Esecuzioni automatiche all'avvio e alla chiusura del menu | ✅ |
| Avvio | Avvio con Windows (chiave Run di HKCU) | ✅ |
| Interfaccia | Icona nella tray (azione del clic sinistro), menu tray, programmi recenti (MRU, anche in sottomenu) | ✅ |
| Interfaccia | Linguette Lista / Cerca (anche nella descrizione, ricerca automatica dopo n caratteri) / Statistiche / About | ✅ |
| Interfaccia | Aggancio ai bordi, opacità, finestra in primo piano, stile ToolWindow, dimensioni bloccate, sfondi sfumati | ✅ (Qt) |
| Interfaccia | Notifiche tipo Messenger, messaggi con "Non domandare più" e relativo reset | ✅ notifiche native di Windows 11 o Qt |
| Statistiche | Sistema e disco; associazioni, protocolli, hotkey, collegamenti, programmi da eseguire come admin | ✅ |
| Software | "Installa Software": zip X-Software (`x-*.ini` va in XDrive, il resto in Bin; `english_users\`) e Portable Software (procedura guidata copia/sposta) | 🔧 **Deciso (10/12):** tre tipi, cioè py-Software (`py-*.ini`, zip con `Bin\`, `Lib\`, `User\`, `ReadMe\`), X-Software e Portable. Launcher e INI di py-Software e X-Software vanno in `py-Drive\` se esiste, altrimenti in `XDrive\` se esiste; se ci sono entrambe vince `py-Drive\`, se non c'è nessuna delle due si crea `py-Drive\`. La voce va nella categoria letta da `[Group]` |
| Software | "Esporta"/"Rimuovi Software": crea il pacchetto prima di eliminare, conserva User e Lib, salva le proprietà | ✅ |
| Software | X Expert (modifica INI, modifica log, attiva log) e X Credits (dati dell'INI) | ✅ per INI py- e X- |
| Integrazione | Associazioni dei file (estensioni primarie/alternative, import da CAFE) in HKCU\Software\Classes, con backup e ripristino alla chiusura | ⛔ **Deciso (10/12):** non implementata; nell'interfaccia appare disabilitata e il sorgente spiega perché (UserChoice protetta da hash da Windows 8) |
| Integrazione | Protocolli mailto/http/ftp | ⛔ **Deciso (10/12):** come le associazioni |
| Integrazione | Hotkey globali (RegisterHotKey) | ✅ |
| Integrazione | Collegamenti temporanei sul Desktop e in "Invia a" mentre il menu è aperto | ✅ |
| Integrazione | Drive virtuali (subst, anche come admin, opzione per lasciarli montati) | ✅ con DefineDosDevice |
| Integrazione | Creazione di autorun.inf sulla chiavetta | 🔧 **Deciso (10/12):** scrive `autorun.inf` con solo `icon=` e `label=` (senza `open=`, che Windows 7+ ignora); la documentazione avvisa che alcuni antivirus segnalano i file autorun.inf |
| Web | Controllo aggiornamenti (`winpenpack.com/update/update.xml.zip`) | 🔧 **Deciso (10/12):** elenco py-PenPack. Uno strumento genera `update.xml.zip` (stesso formato letto dall'originale: `<item>` con `name`, `version`, `revision`, `link`, `pubDate`) dai progetti di py-Software e lo carica nella radice dei file su SourceForge a ogni rilascio. L'URL resta configurabile (`Download List`); il vecchio URL winpenpack.com è sostituito e commentato |
| Web | Cerca su winPenPack, forum, donazioni, contatti | 🔧 **Deciso (10/12):** per ora tutti i link (Home, Supporto, Cerca, pagina di download) puntano a https://github.com/UncleDan/py-PenPack; contatti e donazioni disattivati; nell'About restano i crediti e il link storico a winpenpack.com, segnato come non più attivo |
| Dati | Backup giornaliero dell'XML (al massimo N), file `.bak` | ✅ |
| Dati | Cache e estrazione delle icone, icone delle cartelle | ✅ riusando py-IconExtract |
| Lingue | INI it/en/es/sv con chiavi per finestra | ✅ stesso formato; es/sv riprese dagli originali |

## 5. Rischi tecnici

1. **Associazioni dei file su Windows 10/11** (deciso il 10/12: funzione disabilitata, spiegazione nei commenti): l'originale scrive
   `FileExts\.ext\UserChoice\ProgId`. Da Windows 8 questa chiave è protetta da un
   hash e Windows ripristina l'associazione predefinita. Proposta:
   - registrare i programmi in "Apri con" (`OpenWithProgids` / `Applications\`),
     senza toccare il predefinito;
   - per il predefinito, aprire la pagina delle Impostazioni di Windows;
   - documentare la differenza, come già deciso per le differenze a 64 bit.
2. **Avvio lento da chiavetta con PySide6 in un unico exe:** un exe `--onefile`
   estrae ~60–100 MB nella cartella TEMP a ogni avvio. **Deciso il 10/12 (§8.5):** misurare prima di scegliere tra
   - `--onedir`, che avvia più in fretta ma lascia molti file accanto all'exe;
   - `--onefile` con solo i moduli Qt necessari (QtCore, QtGui, QtWidgets) e UPX
     disattivato;
   - misurare entrambi sulla chiavetta prima di scegliere.
3. **Elevazione globale:** serve un canale sicuro tra il menu e il processo elevato
   (named pipe con ACL limitata all'utente), altrimenti altri programmi potrebbero
   farsi avviare come admin.
4. **Fedeltà della GUI:** WinForms e Qt hanno controlli diversi (TaskDialog, tooltip
   personalizzati, pannelli a scorrimento). L'obiettivo è "il più simile possibile",
   non identico al pixel.
5. **Collegamenti `.lnk`:** con `pywin32` o con `comtypes`/ctypes su IShellLink.
   Meglio ctypes, per non aggiungere dipendenze.

## 6. Architettura proposta

```
py_penpack/
  model/      menu (XML ↔ oggetti, round-trip senza perdite), opzioni INI, MRU, percorsi
  shell/      avvio, admin/elevazione, hotkey, collegamenti, subst, associazioni, avvio con Windows
  install/    installazione, esportazione e rimozione di pacchetti py-/X-/Portable
  ui/         finestra principale (albero, linguette), tray, finestre di proprietà, opzioni, statistiche
  i18n/       lettura dei file Lang INI originali
py_penpack.py      punto di ingresso
build.bat          PyInstaller, solo bytecode, Python 3.14, 64 bit
tests/             unittest come in py-Launcher
```

Riutilizzi da py-Launcher: `py_iconextract.py`, lettura INI e cfg, struttura di
build, test e documentazione.

## 7. Fasi

| Fase | Contenuto | Risultato verificabile |
|---|---|---|
| M0 ✅ | Decisioni aperte; screenshot dell'originale come riferimento (fatto il 10/12) | decisioni in §8, cartella [`riferimenti/`](riferimenti/README.md) |
| M1 | Modello dati: lettura e scrittura di XML e INI, percorsi, import da `winPenPack\` | test: round-trip identico dei 4 XML di esempio |
| M2 | Finestra principale: albero, avvio, tray, MRU, ricerca, modifica, drag&drop, proprietà | il menu si usa per lanciare i pacchetti py-PenPack |
| M3 | Opzioni, lingue, backup, esecuzioni automatiche, avvio con Windows | finestra opzioni completa nelle 4 lingue |
| M4 | Integrazione: admin ed elevazione, hotkey, collegamenti, subst, associazioni e protocolli | test su Windows 11 con pulizia del registro alla chiusura |
| M5 | Installazione, esportazione e rimozione di software; X Expert e Credits; statistiche | installazione degli zip py-VideoLAN e py-Firefox dal menu |
| M6 | Documentazione IT/EN, build, release 1.0, pacchetto per SourceForge | `py-PenPack_1.0_win64.zip` |

## 8. Decisioni

1. ~~Nome~~ – deciso il 10/12: per ora resta "py-PenPack", senza loghi winPenPack, con la nota "basato su winPenPack, ma non affiliato al winPenPack Team" in README e About. **Da fare più avanti:** ragionare su un nome alternativo per un rebranding.
2. ~~Cartelle e file~~ – deciso il 10/12: usa `py-PenPack\` (con `User\py-penpack_launcher\py-penpack.xml`, `py-PenPack.ini`, `py-Drive\`) se esiste, altrimenti `winPenPack\` (con i nomi originali) se esiste, altrimenti crea `py-PenPack\`. Nessuna domanda all'utente, stesso formato XML/INI.
3. ~~Licenza~~ – deciso il 10/12: py-PenPack GPL v3 o successiva; py-Launcher resta GPL v2; nei pacchetti due file di licenza.
4. ~~Icone~~ – deciso il 10/12: icona generale del programma uguale a quella di py-Launcher (https://github.com/UncleDan/py-Launcher/tree/main/icon, `default.ico` e `default.svg`), anche per lo splash; icone dei comandi dal set Fluent UI System Icons (licenza MIT).
5. ~~Build~~ – deciso il 10/12: in M2 si misurano dalla chiavetta due build, `--onefile` con solo QtCore/QtGui/QtWidgets e `--onedir` con la cartella in `py-PenPack\Lib\`, e si sceglie in base a tempi di avvio e dimensioni.
6. ~~Elevazione globale~~ – deciso il 10/12: copia admin di supporto.
7. ~~Associazioni dei file~~ – deciso il 10/12: funzione disabilitata.
8. ~~Link web~~ – deciso il 10/12 (vedi tabella).
9. ~~Lingue~~ – deciso il 10/12: tutte e 4 nello stesso formato INI. Italiano e inglese curati da noi; spagnolo e svedese ripresi dagli originali, con i testi nuovi tradotti e segnati "da rivedere da un madrelingua".
