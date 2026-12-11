# py-PortaPack

<p align="center"><b>Programmi portatili per Windows 10/11 a 64 bit</b><br>
<i>Portable programs for 64-bit Windows 10/11</i></p>

<table align="center">
  <tr>
    <td align="center" valign="top" width="20%"><a href="https://github.com/pyportapack/py-PortaPack"><img src="https://raw.githubusercontent.com/pyportapack/py-Launch/1.3.1-branch/alternative-icons/azzurro_py-PortaPack.svg" width="80" alt="py-PortaPack"><br><b>py-PortaPack</b></a><br>la suite portabile e il suo menu, clone Python del menu di winPenPack<br><i>the portable suite and its menu, a Python clone of the winPenPack menu</i></td>
    <td align="center" valign="top" width="20%"><a href="https://github.com/pyportapack/py-Launch"><img src="https://raw.githubusercontent.com/pyportapack/py-Launch/1.3.1-branch/alternative-icons/verde_O.svg" width="80" alt="py-Launch"><br><b>py-Launch</b></a><br>il launcher che rende portatile un programma<br><i>the launcher that makes a program portable</i></td>
    <td align="center" valign="top" width="20%"><a href="https://github.com/pyportapack/py-Software"><img src="https://raw.githubusercontent.com/pyportapack/py-Launch/1.3.1-branch/alternative-icons/arancio_B.svg" width="80" alt="py-Software"><br><b>py-Software</b></a><br>i progetti dei launcher, uno per programma<br><i>launcher projects, one per program</i></td>
    <td align="center" valign="top" width="20%"><a href="https://github.com/pyportapack/py-MultiPack"><img src="https://raw.githubusercontent.com/pyportapack/py-Launch/1.3.1-branch/alternative-icons/blu_S.svg" width="80" alt="py-MultiPack"><br><b>py-MultiPack</b></a><br>avvia insieme più suite, con o senza unità virtuali<br><i>starts several suites together, with or without virtual drives</i></td>
    <td align="center" valign="top" width="20%"><a href="https://sourceforge.net/projects/py-portapack/files/"><img src="https://raw.githubusercontent.com/pyportapack/py-Launch/1.3.1-branch/alternative-icons/rosso_D.svg" width="80" alt="Download"><br><b>Download</b></a><br>i pacchetti pronti su SourceForge<br><i>ready-made packages on SourceForge</i></td>
  </tr>
</table>

Ogni programma si avvia da una sua cartella, anche su una chiavetta USB, e tiene
lì impostazioni, profilo e dati, senza installazione. I launcher `py-<Nome>.exe`
sono compilati con py-Launch, clone Python di X-Launcher 1.5.4;
py-PortaPack Menu, clone Python del menu di winPenPack, li raccoglie e li avvia;
py-MultiPack avvia insieme più suite tenute una accanto all'altra.

*Each program starts from its own folder, even on a USB stick, and keeps its
settings, profile and data there, without installation. The `py-<Name>.exe`
launchers are built with py-Launch, a Python clone of X-Launcher 1.5.4;
py-PortaPack Menu, a Python clone of the winPenPack menu, gathers and starts
them; py-MultiPack starts several side-by-side suites together.*

> py-Launch e py-PortaPack sono cloni Python indipendenti di X-Launcher e del
> menu di winPenPack (winPenPack Net Menu), basati sul lavoro del progetto
> [winPenPack](http://www.winpenpack.com/) (Danilo Leggieri, Gabriele
> Tittonel, Roberto Bragaglia e winPenPack Development Team). Non sono prodotti
> ufficiali di winPenPack. Codice scritto con l'assistenza di un'IA (Claude) e
> verificato con test automatici.
>
> *py-Launch and py-PortaPack are independent Python clones of X-Launcher and
> of the winPenPack menu (winPenPack Net Menu), based on the work of the
> winPenPack project. They are not official winPenPack products. Code written
> with the help of an AI (Claude) and checked with automated tests.*

---

**py-PortaPack** — *Your portable software suite, powered by Python.*
La suite portabile: struttura delle cartelle, pacchetti e py-PortaPack Menu,
clone Python del menu di winPenPack (winPenPack Net Menu).
*The portable suite: folder layout, packages and py-PortaPack Menu, a Python
clone of the winPenPack menu (winPenPack Net Menu).*

[Italiano](#italiano) · [English](#english)

---

## Italiano

### Stato

py-PortaPack Menu sarà il clone Python del menu di winPenPack: lo stesso menu
ad albero, con icona nella tray, per cercare e avviare i programmi portatili.
È in fase di progettazione: questo repository ne conterrà i sorgenti. Nel frattempo ogni programma si usa da solo: scarica il
pacchetto da [SourceForge](https://sourceforge.net/projects/py-portapack/files/),
estrailo e avvia `py-<Nome>.exe`.

### Dove si trova cosa

- **py-Launch**: il launcher, gli strumenti di build e la documentazione
  per creare un nuovo launcher.
- **py-Software**: un progetto per ogni programma (INI del launcher,
  impostazioni di build, icona).
- **SourceForge**: i pacchetti pronti, nella cartella `py-Software/`.

---

## English

### Status

py-PortaPack Menu will be the Python clone of the winPenPack menu: the same
tree menu, with a tray icon, to search and start the portable programs. It is
being designed: this repository will hold its source.
In the meantime each program can be used on its own: download the package
from [SourceForge](https://sourceforge.net/projects/py-portapack/files/),
extract it and run `py-<Name>.exe`.

### Where to find what

- **py-Launch**: the launcher, the build tools and the documentation to
  create a new launcher.
- **py-Software**: one project per program (launcher INI, build settings,
  icon).
- **SourceForge**: the ready-made packages, in the `py-Software/` folder.
