# faf.net — Amiga Workbench 1.3 im Browser

[English](README.md) · **Deutsch**

Wer https://faf.net aufruft, landet auf einem nachgebauten **Amiga-Workbench-1.3-Desktop**:
AmigaDOS-Boot, Fenster, Schubladen, Menüs, Topaz-Schrift, Originalpalette — alles in einer
einzigen HTML-Datei, gezeichnet auf einem Canvas mit echtem Hires-Raster (Pixel doppelt so
hoch wie breit). Keine Frameworks, kein Build-Schritt, keine Tracker.

## Dateien

| Datei | Inhalt |
|---|---|
| `index.html` | die Workbench (HTML/CSS/JS inline, Topaz-8 eingebettet) |
| `kickstart13.png` | die Workbench-1.3-Diskette mit Hand, im Fenster „Kickstart 1.3“ |
| `tut.png` | das Deluxe-Paint-Bild „King Tut“ (Avril Harrison, 1985), als Textgrafik zu sehen über das Icon „King Tut“ in der Schublade System |
| `elite.png` | das Triple-Elite-Rangabzeichen aus Elite Dangerous, als Textgrafik zu sehen über das Icon „Elite“ in der Schublade Games |
| `favicon.svg`, `favicon.ico`, `og.png` | das Disketten-Symbol für den Browser-Tab und das Vorschaubild für geteilte Links |
| `404.html` | die Seite für Adressen, die es nicht gibt: eine Guru Meditation |
| `sitemap.xml`, `robots.txt`, `.htaccess` | Sitemap, Regeln für Suchmaschinen und die Serverregeln (ein Hostname, Kompression, Caching, Sicherheits-Header) |
| `pgpkey.asc` | der öffentliche OpenPGP-Schlüssel (auch bei keys.openpgp.org und per WKD) |
| `lokale-ki/`, `local-ai/` | die Seite „Liberbench: Lokale KI auf dem NAS“ auf Deutsch und Englisch, so wie sie unter faf.net/lokale-ki und faf.net/local-ai ausgeliefert wird. Gebaute Ausgabe: Quelle und Generator liegen in [faf-net/liberbench-ugreen-idx6011](https://github.com/faf-net/liberbench-ugreen-idx6011) (`web/bau.py`), diese Dateien also nicht hier bearbeiten. Schriften unter der SIL Open Font License, siehe `fonts/LIZENZ.md` im jeweiligen Ordner. |

**Deployment:** alles aus diesem Repo ins Web-Root, fertig.

## Was drin ist

```
 Desktop   faf.net · RAM DISK · DF1:NDOS
 faf.net   About · PGP Key · Local AI
           System · Utilities · GitHub (Schublade)
           Games · Trashcan
 GitHub    Workbench · faf-net · faf.net · Workbench.git · iDX eGPU · strata-xtx · Mail MCP
 Trashcan  Windows95.exe
 System    Kickstart · Shell · Clock · Prefs
 Utilities X-Copy · VirusX · SysInfo · SCA-Virus · ByteBandit · Calculator
 Games     Caves · Bitlings · Elite
```

- **Workbench:** Fenster ziehen, skalieren, schließen, Tiefe; Icons auswählen (Komplementfarben,
  Schubladen ziehen sich auf) und per Doppelklick öffnen (Touch: ein Fingertipp;
  die Titelleiste sagt es, bis das erste Icon geöffnet wurde); Rechtsklick-Menü (Touch: Titelleiste
  antippen) mit Clean Up, Version u. a.; Amiga-Mauszeiger samt „Zz“-Wolke.
- **Tastatur:** Pfeiltasten wählen ein Icon oder einen Knopf, Eingabe öffnet oder drückt, Esc schließt das
  Fenster; Tab führt weiter zu gewöhnlichen Links. Zwei Finger zoomen die Workbench. Ohne JavaScript zeigt die
  Seite die Links.
- **Schublade GitHub:** jedes öffentliche Repository als Icon, das es auf GitHub öffnet.
- **Palette:** Icon „Workbench“ in der Schublade GitHub schaltet die vier Farbregister zwischen Original 1.3 und dem
  **Workbench Design 1.0** um — ein persönliches Design-System in warmen, gedämpften Farben mit
  einem einzigen Akzent in Bernstein, benannt nach dem Betriebssystem des Amiga
  ([faf-net/workbench](https://github.com/faf-net/workbench)).
- **Deutsch oder Englisch:** der Schalter DE|EN oben links in der Titelleiste des Bildschirms schaltet alle Texte der Workbench um (Menüs, Fenstertitel, Icon-Namen,
  Systemanfragen, Info, Information, Meldungen der Shell); ebenso *Spezial → English/Deutsch*
  und `lang de|en` in der Shell. Die Wahl merkt sich der Browser; beim ersten Besuch gilt die
  Browsersprache, `?lang=de` oder `?lang=en` erzwingt eine. Boot-Text, Guru, Viren, X-Copy und
  die Spiele bleiben im englischen Original.
- **Speicher wie auf einem A500 mit 512K Chip-RAM:** Fenster kosten Speicher; wird es knapp,
  kommt „Not enough memory“, beim dritten Versuch in Folge eine Guru Meditation.
- **AmigaShell:** `help`, `ki` (der Bericht über lokale KI), `dir`, `info`, `avail`, `date`, `type about`, `version`, `xcopy`,
  `virusx`, `sysinfo`, `caves`, `bitlings`, `reboot`, `sound off|on`, `lang de|en`, `guru` …
- **Clock** mit Rauten, Rautenzeigern und Datum; **Kickstart**-Bild im Fenster.
- **X-Copy:** Nachbau des Original-Bildschirms (Cachet 1988) mit Modi, START/END,
  Laufwerken und Spurrastern; COPY nach DF1: macht aus der NDOS-Diskette eine Kopie.
- **Viren (harmlos, nur wenn man sie öffnet):** **SCA** (1987) mit Originalmeldung; **Byte Bandit**
  (1988) — Bildschirm wird dunkel, Tastatur „tot“, Bootblock-String glimmt auf. **VirusX**
  findet und entfernt beide.
- **DF1:NDOS** → Requester „Not a DOS disk“.
- **SysInfo:** ein A500 neben dem Rechner des Besuchers (nichts verlässt den Browser).
- **DIAMOND CAVES:** Höhlenspiel im Stil von Boulder Dash — graben, Diamanten, fallende
  Felsen, Glühwürmchen und Schmetterlinge, erzeugte Höhlen mit steigender Schwierigkeit,
  Highscore im Browser. Pfeiltasten/WASD, Leertaste, R, Esc; am Handy Wischen oder Steuerkreuz.
- **BITLINGS:** Wusel-Puzzle im Geist des Klassikers von 1991, mit eigenem Namen, eigenen
  kleinen Robotern und acht eigenen Leveln. Acht Fähigkeiten (klettern, schweben, sprengen,
  blocken, bauen, tunneln, schräg graben, graben), Auswurfrate, Pause, Zeitraffer und Atombombe;
  gezeichnet in den vier Workbench-Farbregistern, Palette und Prefs färben es also mit um.
  Der Fortschritt bleibt im Browser. Maus oder Touch; 1–8, P, F, N, R, Esc.
- **Windows95.exe** liegt im Trashcan. Es braucht einen richtigen Computer; wer es trotzdem
  startet, bekommt auf einem eigenen Screen den Bluescreen. Eine Taste führt zurück,
  Strg+Alt+Entf startet den Amiga neu.
- **Calculator** (Utilities, Original-Icon von 1.3) mit den vier Grundrechenarten, ± und zwölf Stellen;
  bedienbar mit Maus und Tastatur (Ziffern, + - * /, Enter, Rücktaste, Esc, Entf).
- **Prefs** stellt die vier Farbregister mit R/G/B-Reglern ein, 16 Stufen je Farbe wie beim A500
  (4.096 Farben); Use gilt für den Besuch, Save dauerhaft, Reset holt die Palette zurück.
- **Info** (Workbench-Menü, rechte Maustaste) zeigt Name, Typ, Blöcke, Bytes und Kommentar des
  gewählten Icons.
- **Screens** lassen sich wie beim echten Amiga an der Titelleiste herunterziehen; die
  Tiefen-Gadgets und Alt+M wechseln sie.
- **PGP Key:** OpenPGP-Schlüssel (ed25519/cv25519, Fingerabdruck `1E27 72BA 59E0 791E 146C CB23 5F8D 266C 7127 8827`)
  mit Mail, Download und einem Schlüsselfenster mit Copy. Die E-Mail-Adresse steht nirgends als Text
  im Quelltext — sie wird erst zur Laufzeit zusammengesetzt und nur auf den Canvas gezeichnet.

## Herkunft und Rechte

- **Topaz a500** (Kickstart 1.x) als Bitmap von dMG/t!s^dS!, rewtnull/amigafonts,
  GPL mit Font-Ausnahme; Topaz © Amiga Inc.
- Icons, Fenster, X-Copy-Bildschirm, Spielgrafik und Töne sind selbst gezeichnet bzw. per
  WebAudio erzeugt. X-Copy, SCA, Byte Bandit, VirusX und Boulder Dash sind Hommagen;
  deren Namen und Marken gehören den jeweiligen Rechteinhabern.
- Beschreibung der Viren nach der Amiga Virus Encyclopedia (vht-dk.dk).
- Die Workbench-Icons (Disk, Schublade, Trashcan, Shell, Clock, Notepad als About, Preferences,
  DiskCopy als X-Copy) sind direkt aus den `.info`-Dateien der Diskette Workbench1.3 gelesen,
  samt originaler Hervorhebung; Palette von der Extras-1.3-Disk; RAM-Disk und Fenster-Gadgets sind an einem echten
  1.3-Bildschirm geprüft, zuerst ausgemessen an [TAWS](https://www.taws.ch/WB.html) von Michael Rupp.
  Alles davon ist © Commodore-Amiga und fällt nicht unter die MIT-Lizenz (siehe `NOTICE`).
- Der Bluescreen ist eine Parodie mit eigenem Text; Windows ist eine Marke von Microsoft.
- `kickstart13.png` zeigt die Kickstart-1.3-Grafik (© Commodore-Amiga) als Zitat.

## Lizenz

Eigener Code und eigene Grafik: **MIT** (siehe `LICENSE`, Fremdanteile in `NOTICE`). Ausgenommen sind die Topaz-Schrift
(GPL mit Font-Ausnahme) und `kickstart13.png` (© Commodore-Amiga).
