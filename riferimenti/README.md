# Riferimenti: winPenPack Net Menu 2.9.71 originale

Schermate dell'originale (fase M0 del [piano](../PIANO.md)), catturate il 10/12/2026
su Windows 11 Pro 64 bit con .NET Framework 3.5 SP1, interfaccia in italiano.
Il menu girava da una copia di prova estratta dallo zip ufficiale
`wpp_menu_net_2.9.71.zip`, con il menu di esempio iniziale.

Le immagini sono catturate finestra per finestra (PrintWindow), alla risoluzione reale.
In `03_principale_statistiche.png` nome del computer e utente sono coperti.

## Schermate

| File | Contenuto |
|---|---|
| `01_principale_lista.png` | Finestra principale, linguetta Lista (albero del menu di esempio) |
| `02_principale_cerca.png` | Linguetta Cerca: campo, casella "estendi alla descrizione", pulsante, elenco Nome/Categoria/Versione |
| `03_principale_statistiche.png` | Linguetta Statistiche: sistema, disco, conteggio programmi e categorie (pannelli scorrevoli a sinistra) |
| `04_principale_about.png` | Linguetta About: logo, link al sito, versione, Licenza/Contatti/Supporto, PayPal, autore |
| `05_menu_contestuale_completo.png` | Menu contestuale di una voce, versione completa |
| `06_menu_contestuale_ridotto.png` | Lo stesso menu ridotto (si alterna con il pulsante in fondo) |
| `07_menu_tray.png` | Menu dell'icona nella tray: Configurazione, Controlla aggiornamenti, Home, Opzioni, Salva lista, poi l'albero del menu (categorie come sottomenu) ed Esci |
| `10_opzioni_generale.png` | Opzioni → Generale: avvio, finestra (opacità, aggancio ai bordi), linguette |
| `11_opzioni_avanzate.png` | Opzioni → Avanzate: recenti (MRU), backup, hotkey, Expert Mode, ricerca automatica, reset "Non domandare" |
| `12_opzioni_varie.png` | Opzioni → Varie: URL home page, Web Upgrades con URL della lista, lingua, TrayIcon e clic sinistro |
| `13_opzioni_drive_virtuali.png` | Opzioni → Drives Virtuali: elenco, lettera + cartella, aggiungi/rimuovi/salva, "applica come admin", "lascia montati" |
| `20_proprieta_generale.png` | Proprietà di una voce → Generale: nome, descrizione, percorso, parametri, icona |
| `21_proprieta_avanzato.png` | → Avanzato: cartella di lavoro, esecuzione automatica, stato finestra, hotkey, azione all'esecuzione, admin, recenti, collegamenti, nascondi, priorità associazioni |
| `22_proprieta_info.png` | → Info: pagina web ufficiale, versione, "non controllare gli aggiornamenti" |
| `23_proprieta_associazioni.png` | → Associazioni Files (nel clone sarà disabilitata, vedi piano) |
| `24_proprieta_protocolli.png` | → Protocolli mailto, http/https, ftp (nel clone sarà disabilitata) |
| `25_proprieta_categoria.png` | Proprietà di una categoria: nome, icona, descrizione |

Non catturati: splash (è `Resources\splash.png`
nei sorgenti), procedure guidate di installazione/esportazione (serve un menu con programmi).

## Comportamento osservato

- **Primo avvio:** finestra "First Install Choice" per la lingua; copia
  `winpenpack_it.xml` in `winpenpack.xml` e crea `winPenPack.ini` (sezioni
  `[Globalization]` e `[Option]`, valori `Yes`/`No`).
- **File creati accanto ai dati:** `Desktop.ini` nelle cartelle (icone personalizzate),
  `FolderIcons\`, `removeVirtualDrives.bat` (vuoto, per smontare i drive virtuali),
  `winpenpack.bak` al salvataggio, `Backups\winpenpack_launcher\`.
- **Controllo aggiornamenti all'avvio:** con il server morto compare una notifica in
  basso a destra, "Zip corrotto o indirizzo della lista invalido".
- **Registro:** nessuna modifica a `Run` né alle classi di file; Windows aggiunge solo
  la voce MuiCache (nome dell'app) che crea per ogni programma avviato.
- **Nessun `autorun.inf`** creato (opzione disattivata nel menu di prova).
- **Finestra principale:** 266×479 px, senza barra dei menu; tutte le funzioni passano
  dal menu contestuale e dalla tray.
