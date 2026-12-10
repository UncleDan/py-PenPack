# py-PortaPack

<p align="center"><b>Programmi portatili per Windows 10/11 a 64 bit</b><br>
<i>Portable programs for 64-bit Windows 10/11</i></p>

<table align="center">
  <tr>
    <td align="center" valign="top" width="25%"><a href="https://github.com/UncleDan/py-PortaPack"><img src="https://raw.githubusercontent.com/UncleDan/py-Launcher/main/icon/default.svg" width="80" alt="py-PortaPack"><br><b>py-PortaPack</b></a><br>il menu dei programmi, clone Python del menu di winPenPack<br><i>the program menu, a Python clone of the winPenPack menu</i></td>
    <td align="center" valign="top" width="25%"><a href="https://github.com/UncleDan/py-Launcher"><img src="https://raw.githubusercontent.com/UncleDan/py-Launcher/main/alternative-icons/verde_O.svg" width="80" alt="py-Launcher"><br><b>py-Launcher</b></a><br>il launcher che rende portatile un programma<br><i>the launcher that makes a program portable</i></td>
    <td align="center" valign="top" width="25%"><a href="https://github.com/UncleDan/py-Software"><img src="https://raw.githubusercontent.com/UncleDan/py-Launcher/main/alternative-icons/arancio_B.svg" width="80" alt="py-Software"><br><b>py-Software</b></a><br>i progetti dei launcher, uno per programma<br><i>launcher projects, one per program</i></td>
    <td align="center" valign="top" width="25%"><a href="https://sourceforge.net/projects/py-PortaPack/files/"><img src="https://raw.githubusercontent.com/UncleDan/py-Launcher/main/alternative-icons/rosso_R.svg" width="80" alt="Download"><br><b>Download</b></a><br>i pacchetti pronti su SourceForge<br><i>ready-made packages on SourceForge</i></td>
  </tr>
</table>

Ogni programma si avvia da una sua cartella, anche su una chiavetta USB, e tiene
lì impostazioni, profilo e dati, senza installazione. I launcher `py-<Nome>.exe`
sono compilati con py-Launcher, clone Python di X-Launcher 1.5.4; il menu
py-PortaPack, clone Python del menu di winPenPack, li raccoglie e li avvia.

*Each program starts from its own folder, even on a USB stick, and keeps its
settings, profile and data there, without installation. The `py-<Name>.exe`
launchers are built with py-Launcher, a Python clone of X-Launcher 1.5.4; the
py-PortaPack menu, a Python clone of the winPenPack menu, gathers and starts
them.*

> py-Launcher e py-PortaPack sono cloni Python indipendenti di X-Launcher e del
> menu di winPenPack (winPenPack Net Menu), basati sul lavoro del progetto
> [winPenPack](http://www.winpenpack.com/) (Danilo Leggieri, Gabriele
> Tittonel, Roberto Bragaglia e winPenPack Development Team). Non sono prodotti
> ufficiali di winPenPack. Codice scritto con l'assistenza di un'IA (Claude) e
> verificato con test automatici.
>
> *py-Launcher and py-PortaPack are independent Python clones of X-Launcher and
> of the winPenPack menu (winPenPack Net Menu), based on the work of the
> winPenPack project. They are not official winPenPack products. Code written
> with the help of an AI (Claude) and checked with automated tests.*

---

**py-PortaPack** — il menu dei programmi portatili, clone Python del menu di
winPenPack (winPenPack Net Menu).
*The portable program menu, a Python clone of the winPenPack menu
(winPenPack Net Menu).*

[Italiano](#italiano) · [English](#english)

---

## Italiano

### Stato

py-PortaPack sarà il clone Python del menu di winPenPack: lo stesso menu ad
albero per avviare i programmi portatili. È in fase di progettazione: questo repository ne conterrà i
sorgenti. Nel frattempo ogni programma si usa da solo: scarica il
pacchetto da [SourceForge](https://sourceforge.net/projects/py-PortaPack/files/),
estrailo e avvia `py-<Nome>.exe`.

### Dove si trova cosa

- **py-Launcher**: il launcher, gli strumenti di build e la documentazione
  per creare un nuovo launcher.
- **py-Software**: un progetto per ogni programma (INI del launcher,
  impostazioni di build, icona).
- **SourceForge**: i pacchetti pronti, nella cartella `py-Software/`.

---

## English

### Status

py-PortaPack will be the Python clone of the winPenPack menu: the same tree
menu to start the portable programs. It is being designed: this repository will hold its source.
In the meantime each program can be used on its own: download the package
from [SourceForge](https://sourceforge.net/projects/py-PortaPack/files/),
extract it and run `py-<Name>.exe`.

### Where to find what

- **py-Launcher**: the launcher, the build tools and the documentation to
  create a new launcher.
- **py-Software**: one project per program (launcher INI, build settings,
  icon).
- **SourceForge**: the ready-made packages, in the `py-Software/` folder.
