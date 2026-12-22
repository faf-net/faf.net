# faf.net — Amiga Workbench 1.3 in the browser

**English** · [Deutsch](README.de.md)

Visit https://faf.net and you land on a recreated **Amiga Workbench 1.3 desktop**:
AmigaDOS boot, windows, drawers, menus, the Topaz font and the original palette — all in a
single HTML file, drawn on a canvas with a true hires raster (pixels twice as tall as they are
wide). No frameworks, no build step, no trackers.

## Files

| File | Contents |
|---|---|
| `index.html` | the Workbench (HTML/CSS/JS inline, Topaz 8 embedded) |
| `kickstart13.png` | the Workbench 1.3 disk in hand, shown in the "Kickstart 1.3" window |
| `tut.png` | the Deluxe Paint picture "King Tut" (Avril Harrison, 1985), shown as a text graphic from the "King Tut" icon in the System drawer |
| `elite.png` | the Triple Elite rank badge from Elite Dangerous, shown as a text graphic from the "Elite" icon in the Games drawer |
| `favicon.svg`, `favicon.ico`, `og.png` | the disk icon for the browser tab and the preview picture for shared links |
| `404.html` | the page for addresses that do not exist: a Guru Meditation |
| `sitemap.xml`, `robots.txt`, `.htaccess` | sitemap, crawler rules and the server rules (one host name, compression, caching, security headers) |
| `pgpkey.asc` | the OpenPGP public key (also on keys.openpgp.org and via WKD) |
| `lokale-ki/`, `local-ai/` | the page "Liberbench: Local AI on a NAS" in German and English, as served at faf.net/lokale-ki and faf.net/local-ai. Built output: the source and the generator live in [faf-net/liberbench-ugreen-idx6011](https://github.com/faf-net/liberbench-ugreen-idx6011) (`web/bau.py`), so do not edit these files here. Fonts under the SIL Open Font License, see `fonts/LIZENZ.md` in each folder. |

**Deployment:** copy everything in this repository to the web root. Done.

## What's inside

```
 Desktop   faf.net · RAM DISK · DF1:NDOS
 faf.net   About · PGP Key · Local AI
           System · Utilities · GitHub (drawer)
           Games · Trashcan
 GitHub    Workbench · faf-net · faf.net · Workbench.git · iDX eGPU · strata-xtx · Mail MCP
 Trashcan  Windows95.exe
 System    Kickstart · Shell · Clock · Prefs
 Utilities X-Copy · VirusX · SysInfo · SCA-Virus · ByteBandit · Calculator
 Games     Caves · Bitlings · Elite
```

- **Workbench:** drag, resize, close and depth-arrange windows; select icons (complement
  colours, drawers slide open) and open them with a double-click (touch: one tap;
  the title bar says so until the first icon was opened); right-click menu (touch: tap
  the title bar) with Clean Up, Version and more; the Amiga pointer including the "Zz" cloud.
- **Keyboard:** arrow keys select an icon or a button, Enter opens or presses it, Esc closes the window; Tab
  leads on to plain links. Two fingers zoom the Workbench. Without JavaScript the page shows the links.
- **GitHub drawer:** every public repository as an icon that opens it on GitHub.
- **Palette:** the "Workbench" icon in the GitHub drawer switches the four colour registers between the original
  1.3 colours and **Workbench Design 1.0** — a personal design system in warm, muted colours
  with a single amber accent, named after the Amiga's operating system
  ([faf-net/workbench](https://github.com/faf-net/workbench)).
- **English or German:** the DE|EN gadget at the top left of the screen title bar
  switches every Workbench text (menus, window titles, icon labels, requesters, About, Info,
  Shell messages); so do *Special → Deutsch/English* and `lang de|en` in the Shell. The choice
  is kept in the browser; first visits follow the browser language, `?lang=de` or `?lang=en`
  forces one. Boot text, Guru, viruses, X-Copy and the games stay in their original English.
- **Memory like an A500 with 512K chip RAM:** windows cost memory; when it runs low you get
  "Not enough memory", and on the third attempt in a row a Guru Meditation.
- **AmigaShell:** `help`, `ai` (the report on local AI), `dir`, `info`, `avail`, `date`, `type about`, `version`, `xcopy`,
  `virusx`, `sysinfo`, `caves`, `bitlings`, `reboot`, `sound off|on`, `lang de|en`, `guru` …
- **Clock** with diamond markers, diamond-shaped hands and the date; the **Kickstart** picture
  in a window.
- **X-Copy:** a recreation of the original screen (Cachet, 1988) with modes, START/END, drives
  and track grids; COPY to DF1: turns the NDOS disk into a copy.
- **Viruses (harmless, only when you open them):** **SCA** (1987) with its original message;
  **Byte Bandit** (1988) — the screen goes dark, the keyboard "dies", the bootblock string
  glows up. **VirusX** finds and removes both.
- **DF1:NDOS** → the "Not a DOS disk" requester.
- **SysInfo:** an A500 next to the visitor's machine (nothing leaves the browser).
- **DIAMOND CAVES:** a cave game in the spirit of Boulder Dash — digging, diamonds, falling
  boulders, fireflies and butterflies, generated caves of rising difficulty, high scores kept
  in the browser. Arrow keys/WASD, space, R, Esc; on phones swipe or use the on-screen pad.
- **BITLINGS:** a walker puzzle in the spirit of the 1991 classic, with its own name, its own
  little robots and eight levels of my own. Eight skills (climb, float, bomb, block, build, bash,
  mine, dig), release rate, pause, fast forward and nuke; drawn in the four Workbench colour
  registers, so the palette switch and Prefs recolour it. Progress stays in the browser.
  Mouse or touch; 1–8, P, F, N, R, Esc.
- **Windows95.exe** lies in the Trashcan. It requires a real computer; run it anyway and it
  crashes on a screen of its own, blue screen and all. Any key brings you back, Ctrl+Alt+Del
  reboots the Amiga.
- **Calculator** (Utilities, original 1.3 icon) with the four rules, ± and twelve digits; works with
  the mouse and the keyboard (digits, + - * /, Enter, Backspace, Esc, Del).
- **Prefs** edits the four colour registers with R/G/B sliders, 16 steps per gun like the A500
  (4096 colours); Use keeps them for the visit, Save for good, Reset goes back to the palette.
- **Info** (Workbench menu, right mouse button) shows name, type, blocks, bytes and comment of
  the selected icon.
- **Screens** can be pulled down by their title bars, as on a real Amiga; the depth gadgets
  and Alt+M flip them.
- **PGP Key:** OpenPGP key (ed25519/cv25519, fingerprint `1E27 72BA 59E0 791E 146C CB23 5F8D 266C 7127 8827`)
  with Mail, Download and a key window with Copy. The e-mail address never appears as text in
  the page source — it is assembled at run time and only drawn onto the canvas.

## Credits and rights

- **Topaz a500** (Kickstart 1.x) bitmap by dMG/t!s^dS!, rewtnull/amigafonts, GPL with font
  exception; Topaz © Amiga Inc.
- Icons, windows, the X-Copy screen, game graphics and sounds are hand-drawn or generated with
  WebAudio. X-Copy, SCA, Byte Bandit, VirusX and Boulder Dash are homages; their names and
  trademarks belong to their respective owners.
- Virus behaviour as described by the Amiga Virus Encyclopedia (vht-dk.dk).
- The Workbench icons (disk, drawer, Trashcan, Shell, Clock, Notepad as About, Preferences,
  DiskCopy as X-Copy) are read straight from the `.info` files of the Workbench1.3 disk, with
  their original highlighting; Palette from the Extras 1.3 disk; RAM disk and the window gadgets checked against a real
  1.3 screen, first measured from [TAWS](https://www.taws.ch/WB.html) by Michael Rupp. All of
  it is © Commodore-Amiga and not covered by the MIT license (see `NOTICE`).
- The blue screen is a parody in its own words; Windows is a trademark of Microsoft.
- `kickstart13.png` shows the Kickstart 1.3 artwork (© Commodore-Amiga) as a quotation.

## License

Own code and own graphics: **MIT** (see `LICENSE`, third-party parts in `NOTICE`). Excluded are
the Topaz font (GPL with font exception) and `kickstart13.png` (© Commodore-Amiga).
