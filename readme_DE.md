# Accessible Book Reader

## Update vom 16. Oktober 2026 — Eigene PN5180-Platine

Eine eigens entwickelte PN5180-PCBA ersetzt nun das manuell modifizierte
Breakout-Board. Das Auftrennen von Leiterbahnen und Auflöten zweier
Zusatzplatinen entfällt damit. Sie ersetzt außerdem die separaten Platinen
[`pn5180_adapter`](hardware/electronics/pn5180_adapter),
[`pn5180_adapter_m`](hardware/electronics/pn5180_adapter_m) und
[`pn5180_relais`](hardware/electronics/pn5180_relais).

Die neue Platine enthält den passenden 10-poligen IDC-Verbinder für die
Verkabelung zum Raspberry Pi sowie ein Relais, das die Antenne bei
Nichtgebrauch von der Schaltung trennt. Dadurch werden Störungen des zweiten
NFC-Lesers verhindert.

Die [Entwicklungs- und Fertigungsdaten](hardware/electronics/pn5180_board)
stehen für die Bestückung beispielsweise bei JLCPCB bereit. Lediglich das
Relais, der IDC-Verbinder, eine 3-polige Buchsenleiste für den
Antennenanschluss und der Kondensator C23 müssen manuell verlötet werden.

C23 dient zur Feinabstimmung der Antenne. Der Keramikkondensator sollte
etwa 10 pF haben. Der genaue Wert wird experimentell ermittelt, indem die
Reichweite des NFC-Lesers mit einem ISO14443A-Tag optimiert wird.

![Eigene PN5180-Platine mit integriertem Antennenrelais und 10-poligem IDC-Verbinder](images/img0050.jpg)

## Update vom 3. Oktober 2026

Die Konstruktionsdateien (`.f3z` / `.f3d`) und zugehörigen STL-Dateien für
`front`, `front2`, `back`, `back2` sowie deren `_dev`-Varianten wurden
aktualisiert, um einen Konstruktionsfehler zu beheben.

Das Teil `camera_block` wurde außerdem so überarbeitet, dass es einfacher
und in höherer Qualität gedruckt werden kann. Es besteht nun aus zwei Teilen,
die mit einer einzelnen Schraube verbunden werden.

![Überarbeiteter zweiteiliger Kamerablock](images/img0049.jpg)

## Projektübersicht

**Gedruckte Bücher hören – und auf Tastendruck erfahren, was bisher geschah.**

![Accessible Book Reader mit aufgelegtem Buch, Lautsprecher, drei Tasten und Lautstärkeregler](images/img0002.jpg)

Der **Accessible Book Reader (ABR)** ist ein Vorlesegerät auf Basis des
Raspberry Pi 5. Er soll Menschen, denen das Lesen gedruckter Texte schwerfällt,
den Zugang zu ihren Büchern erleichtern. Ein aufgeschlagenes Buch auflegen,
eine Taste drücken und zuhören: Zwei Kameras erfassen die Doppelseite,
das Gerät erkennt den Text und liest die Seiten nacheinander vor.
Ein Tonsignal zeigt an, wann von Hand umgeblättert werden kann.

Auch nach einer Lesepause hilft ABR beim Wiedereinstieg: Auf Tastendruck
fasst er die zuletzt erfassten Abschnitte oder den bisher gelesenen Buchinhalt
zusammen. NFC-Tags machen Bücher wiedererkennbar und ordnen ihnen die
gespeicherten Texte und Zusammenfassungen zu. Drei Tasten, ein Drehregler
und gesprochene Hinweise bilden die Bedienoberfläche am Gerät.

ABR verbindet ein eigenes Gehäuse mit eigener Elektronik und offener Software.
Dieses Repository enthält den Programmcode, Schaltpläne, mechanische
Konstruktionsdateien und die Dokumentation für Nachbau und Weiterentwicklung.
Buchsprachenprofile für Deutsch und U.S.-Englisch sind integriert.
Die Texterkennung läuft lokal auf dem Raspberry Pi; Sprachausgabe und
KI-Zusammenfassungen verwenden im aktuellen Betrieb Google-Cloud-Dienste
und benötigen einen Internetzugang sowie ein eingerichtetes Cloud-Konto.

Der reale Geräteaufbau ist erprobt und wird weiterentwickelt. Derzeit stehen
Langzeittests und der Feinschliff der Zusammenfassungen im Mittelpunkt.
Für die Bucherkennung wird aktuell ein modifiziertes Breakout-Board eines
PN5180-NFC-Readers verwendet; der Aufbau ist im Repository dokumentiert.
Parallel wird ein eigener NFC-Reader entwickelt, der sich leichter nachbauen
lassen soll.
Rückmeldungen aus der Nutzung, Erfahrungen beim Nachbau und Beiträge zur
Weiterentwicklung sind willkommen.

Englische Leitfassung: [readme.md](readme.md) ·
[Installation](#installation) ·
[Hardware](hardware/README.md) ·
[Mitwirken](CONTRIBUTING.md) ·
[Lizenz](#lizenz)

## Entwicklungsstand

Der Projektstand ist inzwischen ueber den reinen OCR-/TTS-Prototyp hinaus:

- realer Capture-Pfad mit `2` Pi-Kameras ist verifiziert
- `RapidOCR` laeuft stabil auf dem Pi
- `Google Cloud TTS` ist integriert
- Bedienpanel, NFC-Buchkontext, Seitenspeicherung und automatische
  Seitenausgabe sind implementiert
- E-Mail-Fernwartung fuer Datei-Download und kontrollierten Datei-Upload ist
  implementiert
- mehrere gespeicherte WLAN-Profile koennen automatisch ausgewaehlt oder
  gezielt umgeschaltet werden
- zentrale Buchsprachenprofile fuer Deutsch und U.S.-Englisch steuern
  Runtime-TTS, Kapitelansagen und die RapidOCR-Modellauswahl; Deutsch bleibt
  der kompatible Default
- neue NFC-Buecher speichern ihre Sprache dauerhaft in `book.json`; OCR,
  Ingest, Kapitel, Zusammenfassungen und TTS verhindern gemischte Buchdaten

Der aktuelle Entwicklungsschwerpunkt liegt jetzt auf:

- Stabilisierung und Feinschliff der neuen Abschnitts- und Summary-Ebene
- Langzeittest des integrierten PN5180-Zwei-Reader-Pfads mit
  `ISO14443A` und `ISO15693`

## Aktueller Produktpfad

Der derzeit bevorzugte reale Lauf auf dem Raspberry Pi 5 ist:

- Runtime: `hardware/control_panel_service.py`
- TTS fuer Seiten: `Google Cloud TTS`, Stimme aus dem aktiven Sprachprofil
- Systemhinweise: vorproduzierte WAV-Dateien aus dem Unterordner des aktiven
  Sprachprofils (`system_audio/messages/de/` oder `system_audio/messages/en/`)
- Buchidentifikation: `PN5180`-Gateway ueber UART
- Audiohardware: `MAX98357A` ueber I2S; ALSA-`default` muss systemweit per
  symbolischem Kartennamen auf diese Karte zeigen

Im Runtime-Pfad gilt aktuell:

- beim Start wird die PN5180-Abfrage sofort per `STATUS_START` angestossen
- die beiden Fotos werden aufgenommen, bevor das Ergebnis per `STATUS_FETCH`
  fuer die Buchzuordnung abgeholt wird; die Readerposition bestimmt die
  Seitenorientierung nicht mehr
- `ISO14443A` bleibt der bevorzugte Buchschluessel; ein gleichzeitig gelesener
  `ISO15693`-Tag wird als Alias gespeichert, ein neues Buch kann aber auch
  direkt mit genau einem `ISO15693`-Tag angelegt werden
- vor der eigentlichen Seiten-OCR sucht RapidOCR im vorbereiteten linken Bild
  drei lange Textzeilen und klassifiziert sie als aufrecht oder kopfstehend
- bei kopfstehendem Text werden `case/left.jpg` und `case/right.jpg`
  vertauscht; die danach rechte Seitendatei wird genau einmal um `180` Grad
  gedreht
- jede zuverlaessige Erkennung aktualisiert
  `library/<TAG_ID>/state/page_orientation.json`; textarme oder leere Seiten
  verwenden diesen Merker und fuehren nicht zum Abbruch
- beide Seiten werden zuerst komplett aufgenommen
- danach wird links vor rechts verarbeitet
- Bildvorbereitung, OCR, `PageIngestor` und TTS starten zunaechst nur fuer die
  linke Seite
- waehrend die linke Seite bereits abgespielt wird, folgen Bildvorbereitung,
  OCR, `PageIngestor` und TTS fuer die rechte Seite
- nach vollstaendig abgespielter rechter Seite signalisiert die
  sprachabhaengige Datei `tatata.wav`, dass umgeblaettert werden soll; bei
  Abbruch sowie TTS- oder Wiedergabefehlern bleibt das Signal aus

## Was Jetzt Implementiert Ist

### Laufende Geraetelogik

- langlebiger Frontpanel-Monitor
- `Start / Stop / NFC` fuer echten Lauf `capture -> Bildvorbereitung -> OCR -> page-ingest`
- Heartbeat-Signal waehrend der Wartezeit bis zur ersten Seitenaudio
- abbrechbare Seitenausgabe
- Umblättersignal nur nach erfolgreichem Abschluss der ganzen Doppelseite;
  bei abgebrochener Seitenausgabe wird es nicht abgespielt
- Lautstaerkeregelung ueber EC11-Flankeninterrupts mit threadsicherem
  Sollwert; wirkt blockweise auch waehrend `bing.wav` und Seitenaudio
- Buch-Loeschdialog ueber Dreifachtaste und `EC11`-Taster
- persistente, buchweise Nutzerstatistik fuer gescannte Seiten,
  Vorlesedauer und beide Zusammenfassungsfunktionen; taeglicher E-Mail-Report
  fuer den Zeitraum `04:00` bis `04:00`, auch an Tagen ohne Nutzung

### Buch- und Seitendaten

- Speicherung pro Buch unter `library/<TAG_ID>/`
- alternative ISO15693-Zuordnungen unter
  `library/<ISO14443A_TAG_ID>/iso15693_tag_ids.txt`
- persistenter OCR-Orientierungsfallback unter
  `library/<TAG_ID>/state/page_orientation.json`
- `BookStore`
- `PageIngestor`
- `ChapterAssembler` fuer 10-20 Seiten lange Abschnitte mit Mid-Page-Grenzen
- `SummaryManager` fuer Abschnitts- und Gesamtzusammenfassungen ueber Gemini
- `PageRecord`-Ablage pro Seite
- `ChapterRecord`-Ablage pro Abschnitt
- `ScanRecord`-Ablage pro Doppelseite
- automatische Seitenausgabe auf Basis von `speak_text`

### Bereits sauber behandelte Textfaelle

- fehlende Seitenzahl auf nur einer Seite eines vollstaendigen Doppelseiten-
  Reports; vorlaeufige Dateien `page_1.json`/`page_2.json` werden nach der
  zweiten Seite durch die abgeleiteten vierstelligen Dateinamen ersetzt
- mehrere Kapitelmarker auf einer Seite
- reine Ueberschriftenseiten wie `INTERMEZZO`
- unvollstaendige Satzreste ueber Seiten hinweg
- Worttrennungen ueber Zeilen und ueber die linke/rechte Seitenkante
- gesperrt gesetzte Woerter wie `U E B E R S C H R I F T` werden fuer die
  Ausgabe ohne Buchstabenabstaende geschrieben
- kurze, vollstaendig grossgeschriebene Ueberschriften werden im
  `speak_text` lesbar geschrieben und als eigener Absatz markiert
- deutsche Vorlesetexte ersetzen `Dr.` durch `Doktor` und `Notre-Dame` durch
  `Notre Damm`; der originalgetreue `clean_text` bleibt unveraendert
  (bereits gespeicherte Seiten erhalten diese Ersetzungen erst bei erneutem
  Page-Ingest)
- kurze eingeklammerte OCR-Artefakte mit Ziffern werden nicht als Satzrest
  auf die Folgeseite uebernommen
- Kapitelansagen als Kardinalzahlen wie `Kapitel zwei`
- deutliche SSML-Pausen vor und nach Kapitelansagen

Wichtig zum aktuellen Satzrest-Verhalten:

- der Satzrest einer rechten Seite wird zusaetzlich unter
  `library/<TAG_ID>/state/pending_right_tail_fragment.json` gehalten
- fehlt die Seitenzahl, wird kein Satzrest aus einer frueheren Aufnahme
  uebernommen; der Pending-Speicher wird nicht als Ersatz fuer eine bekannte
  Vorgaengerseite verwendet
- widerspruechliche Seitenzahlen einer vollstaendigen Doppelseite sperren die
  Uebernahme ebenfalls. Dies wird als `metadata.page_number_sequence_valid=false`
  gespeichert, damit deren Satzreste auch spaeter nicht als Quelle dienen
- bei bekannter Zuordnung hat der Satzrest der gespeicherten rechten
  Seite mit exakt der vorhergehenden Nummer Vorrang. Nachnummerierte
  Anfangsseiten koennen nach erfolgreicher Korrektur wieder als Quelle dienen
- fehlt die nummerierte Vorgaengerseite ganz, darf bei einer vollstaendigen,
  fortlaufend nummerierten Doppelseite der Satzrest aus `pages/page_2.json`
  verwendet werden. Dieser Platzhalter muss eine unnummerierte rechte Seite
  einer anderen Aufnahme sein. Eine vorhandene Vorgaengerseite ohne Satzrest
  loest diesen Fallback nicht aus. Einzelne oder unklar nummerierte aktuelle
  Seiten verwenden ihn ebenfalls nicht
- bei inkrementeller Verarbeitung wartet die Ausgabe der nummerierten linken
  Seite in diesem Spezialfall auf die rechte Seite. Erst nach Pruefung der
  vollstaendigen Doppelseite werden beide Seiten vorgelesen; bei widerspruechlichen
  Nummern ohne den fremden Satzrest
- wird dieselbe Platzhalterseite danach automatisch nachnummeriert, wird ihr
  Satzrest nicht ein zweites Mal vorangestellt
- innerhalb derselben Aufnahme bleibt die Uebernahme von links nach rechts
  erhalten: Diese physische Nachbarschaft ist auch ohne Seitenzahlen bekannt
- eine in sich plausible, aber sachlich falsche OCR-Seitenzahl laesst sich
  allein durch diesen Nummernvergleich nicht erkennen. Bereits gespeicherte
  Vorlesetexte werden durch das Update nicht nachtraeglich bereinigt

### Unnummerierte Anfangsdoppelseite nachtraeglich zuordnen

Nach dem Speichern einer vollstaendigen Doppelseite mit aufeinanderfolgenden
Seitenzahlen prueft der Page Ingestor, ob noch `pages/page_1.json` und
`pages/page_2.json` ohne Seitenzahlen existieren. Sind beide unmittelbar
vorhergehenden Seitenplaetze frei, erhalten diese Anfangsseiten die fehlenden
Nummern. Beispiel: Auf die neu erkannte Doppelseite 7/8 folgt die Korrektur
`page_1.json` → `0005.json` und `page_2.json` → `0006.json`; die internen
Kennungen werden `page_0005` und `page_0006`.

Die Platzhalter muessen links/rechts zu derselben frueheren Aufnahme gehoeren.
Einzelseiten, nicht fortlaufende Nummern, bereits nummerierte Platzhalter oder
ein belegter Zielplatz loesen keine Korrektur aus. Es wird keine vorhandene
nummerierte Seite ueberschrieben. Die Korrektur wird beim Ingest ausgefuehrt,
nicht allein beim Starten des Dienstes.

Aktualisiert werden Scan-Manifeste, Kapitel-Seitenlisten und -Nummernbereiche,
Kapitelgrenzen einschliesslich `next_start_boundary`, der gespeicherte
Abschnittsstand sowie strukturierte Seitenreferenzen in Zustands- und
Zusammenfassungsdateien. Seitenbereiche vorhandener Kapitelzusammenfassungen
werden angepasst; die Zusammenfassungstexte werden dabei nicht neu erzeugt.
Originale OCR-Reports, `metadata.report_page_id`, Scan-Identitaet und Seitentexte
bleiben erhalten. Ein Satzrest der nachnummerierten rechten Seite wird bei
Bedarf in den aktuellen Vorlesetext uebernommen.

Die reparierten Seiten tragen `metadata.page_number_inferred=true`,
`page_number_inference="following_spread"` und die ausloesende Scan-ID unter
`page_number_inference_scan_id`. Im Dienstlog erscheint
`Vorherige Doppelseite nachnummeriert: left:5, right:6; gespeicherte Referenzen aktualisiert.`

## Was Jetzt Neu Hinzugekommen Ist

- Abschnitte werden nach jedem Ingest aus vorhandenen `PageRecord`s gebildet
- Abschnittsenden liegen an der ersten erkannten Kapitelgrenze im Fenster
  `10..20` Seiten
- ohne Kapitelmarke endet ein Abschnitt am letzten vollstaendigen Absatz der
  `20.` Seite; die Folgegrenze wird persistent gespeichert
- abgeschlossene Abschnitte werden unter `library/<TAG_ID>/chapters/`
  gespeichert
- neue Abschnittszusammenfassungen werden direkt beim Erzeugen eines neuen
  Abschnitts ueber Gemini geschrieben
- `Kapitel-/Letzte-Seiten-Zusammenfassung` spricht die letzte
  Abschnittszusammenfassung, erzeugt oder aktualisiert sie bei Bedarf und
  signalisiert waehrenddessen per Intro plus `bing`-Heartbeat
- liegt nach dem letzten abgeschlossenen Abschnitt bereits weiterer Text vor,
  kombiniert dieselbe Taste dessen gespeicherte Zusammenfassung mit dem
  offenen Text zu einer temporaeren aktuellen Rueckschau; diese wird nur
  vorgelesen und nicht gespeichert
- vor dem ersten abgeschlossenen Abschnitt wird der vorhandene offene Text
  allein temporaer zusammengefasst
- `Buch-Zusammenfassung` erzeugt und spricht ein aktuelles
  "Was bisher geschah" in Kapitelreihenfolge, ebenfalls mit Intro plus
  `bing`-Heartbeat
- wenn noch keine Zusammenfassung vorliegt, spielt die Runtime
  `keine_zusammenfassung`

## Installation

Die README ist der Einstieg fuer eine Neuinstallation. Die ausfuehrliche,
hardwarebezogene Schritt-fuer-Schritt-Anleitung einschließlich der
abschließenden Verifikation steht in
[docs_DE/RASPBERRY_PI_SETUP.md](docs_DE/RASPBERRY_PI_SETUP.md).

### 1. Raspberry Pi vorbereiten und Repository auschecken

Empfohlen ist Raspberry Pi OS Lite (64-bit). Nach dem ersten Boot und dem
Systemupdate werden die benoetigten Systempakete installiert:

```bash
sudo apt update
sudo apt full-upgrade -y
sudo apt install -y \
  git curl ca-certificates \
  build-essential pkg-config \
  python3 python3-venv python3-pip python3-dev \
  tesseract-ocr tesseract-ocr-deu \
  libgl1 libopenblas-dev \
  espeak-ng alsa-utils pulseaudio-utils \
  htop tmux

mkdir -p ~/src
git clone https://github.com/lhm0/accessible_book_reader.git ~/src/abr
cd ~/src/abr
```

Die Kameras, der Header-UART und der MAX98357A benoetigen zusaetzlich die in
[docs/RASPBERRY_PI_SETUP.md](docs/RASPBERRY_PI_SETUP.md) beschriebenen
Eintraege in `/boot/firmware/config.txt` sowie die dort dokumentierte
`/etc/asound.conf`. Die Repository-Datei `config.txt` ist eine Referenz fuer
die verifizierte Hardware, darf aber nicht ungeprueft eine vorhandene
Boot-Konfiguration ersetzen. Anschliessend neu starten und Kameras, UART und
Audio wie in der Setup-Anleitung pruefen.

Die Firmware und Verdrahtung des bevorzugten PN5180-Gateways sind unter
[hardware/pn5180_gateway/README.md](hardware/pn5180_gateway/README.md)
dokumentiert. Alternativ steht der PN532-Pfad unter
[hardware/pn532_gateway/README.md](hardware/pn532_gateway/README.md).

### 2. Python-Umgebung installieren

Empfohlen ist eine frische virtuelle Umgebung mit dem normalen `python3`,
nicht mit dem PlatformIO-Python und nicht aus einem anderen Rechner kopiert.

```bash
cd ~/src/abr
python3 -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
python -m pip install -e ".[ocr-rapidocr,dev,tts-google]"
```

Optional:

```bash
pip install ".[ocr-tesseract]"
pip install ".[ocr-paddle]"
```

### 3. Google Cloud fuer TTS und Zusammenfassungen einrichten

Der produktive Dienst benoetigt Application Default Credentials (`ADC`) eines
Google-Cloud-Projekts, in dem die verwendeten APIs und Abrechnung aktiviert
sind. Nach Installation des Google-Cloud-CLI fuer Raspberry Pi OS:

```bash
gcloud services enable \
  texttospeech.googleapis.com \
  aiplatform.googleapis.com \
  --project DEIN_PROJECT_ID
gcloud auth application-default login
gcloud auth application-default set-quota-project DEIN_PROJECT_ID
gcloud config set project DEIN_PROJECT_ID
```

Die Befehle legen die Anmeldedaten ausserhalb des Repositorys unter
`~/.config/gcloud/` ab. Keine Credential-Datei in das Projekt kopieren. Der
systemd-Installer setzt `HOME` auf das Home-Verzeichnis des installierenden
Benutzers, sodass der Dienst dieselben ADC-Daten findet. Alternativ kann ein
Service-Account ueber den von Google dokumentierten ADC-Mechanismus
bereitgestellt werden. Details und Testbefehle stehen in
[docs/RASPBERRY_PI_SETUP.md](docs/RASPBERRY_PI_SETUP.md).

### 4. Lokale Geraetekonfiguration und Dienste

Die Installer werden aus dem Repository mit `sudo` aufgerufen. Sie ermitteln
Benutzer, Home-Verzeichnis, Repository und `.venv` aus der aktuellen
Installation; ein bestimmter Benutzername oder absoluter Projektpfad ist
nicht erforderlich.

```bash
cd ~/src/abr
sudo deploy/install_language_switch.sh
sudo deploy/install_control_panel_service.sh
```

Damit wird `~/.config/abr/device.json` bei Bedarf mit Deutsch als Default
angelegt und der produktive Dienst installiert. Die Sprache kann danach mit
`sudo abr-language de` beziehungsweise `sudo abr-language en` gesetzt werden.
Details stehen in [docs/LANGUAGE_PROFILES.md](docs/LANGUAGE_PROFILES.md).

Weitere Funktionen sind optional:

```bash
# Dauerhafte WLAN-Suche bei Verbindungsverlust installieren
sudo deploy/install_wifi_autoconnect.sh

# Beim ersten Lauf mail.ini anlegen, dann ausfuellen und erneut aufrufen
sudo deploy/install_remote_mail.sh
sudo deploy/install_remote_mail.sh

# Erst nach eingerichteter mail.ini installieren
sudo deploy/install_usage_statistics.sh
```

WLAN-Zugangsdaten bleiben in NetworkManager; neue Profile werden mit den
Befehlen aus [docs/WIFI_PROFILES.md](docs/WIFI_PROFILES.md) interaktiv
angelegt. Die E-Mail-Konfiguration wird im folgenden Abschnitt sowie in
[docs/REMOTE_MAINTENANCE_EMAIL.md](docs/REMOTE_MAINTENANCE_EMAIL.md)
beschrieben.

### Lokale und generierte Konfigurationsdateien

| Pfad | Inhalt und Erzeugung | Im Repository? |
|---|---|---|
| `/boot/firmware/config.txt` | Kamera-, UART- und I2S-Konfiguration; manuell nach Pi-Setup-Anleitung | Nein |
| `/etc/asound.conf` | ALSA-Default fuer MAX98357A; manuell nach Pi-Setup-Anleitung | Nein |
| `~/.config/gcloud/` | Google ADC und Quota-Projekt; durch `gcloud` oder Service-Account | Nein |
| `~/.config/abr/device.json` | Buchsprache; durch `install_language_switch.sh` | Nein |
| `~/.config/abr/mail.ini` | Mailkonto und Empfaenger; neutrale Vorlage durch `install_remote_mail.sh` | Nein |
| NetworkManager-Profile | SSIDs und WLAN-Passwoerter; interaktiv mit `abr.wifi_profiles` | Nein |
| `/etc/systemd/system/abr-*.service` und `abr-*.timer` | Lokale Benutzer- und Projektpfade; durch die jeweiligen Dienst-Installer erzeugt | Nein |
| `calibration/out/cam0_planar.npz`, `cam1_planar.npz` | Mitgelieferte Referenzkalibrierung; fuer abweichende Kameramechanik neu erzeugen | Ja |

Es gibt keine erforderliche `.env`-Datei. API-Schluessel fuer optionale
experimentelle Backends werden nur ueber `OPENAI_API_KEY` beziehungsweise
`ELEVENLABS_API_KEY` aus der lokalen Prozessumgebung gelesen; der produktive
Google-Pfad verwendet ADC.

### 5. Installation pruefen

```bash
cd ~/src/abr
source .venv/bin/activate
python -m pytest -q
systemctl status abr-control-panel.service --no-pager -l
journalctl -u abr-control-panel.service -n 100 --no-pager
```

Danach die Hardware- und Runtime-Verifikation aus
[docs_DE/RASPBERRY_PI_SETUP.md](docs_DE/RASPBERRY_PI_SETUP.md) durchführen.

### Lokale E-Mail-Konfiguration

Persoenliche Mailadressen, Benutzernamen und Passwoerter werden nicht im
Repository gespeichert. Der Mailbetrieb liest sie auf dem Raspberry Pi aus
`~/.config/abr/mail.ini`.

Eine Vorlage wird beim ersten Aufruf von
`sudo deploy/install_remote_mail.sh` mit Dateimodus `0600` angelegt. Danach
die lokale Datei bearbeiten:

```ini
[mail]
address = abr-device@example.com
recipient = owner@example.com
username = abr-device@example.com
password = PASSWORT_FUER_E_MAIL_PROGRAMME
smtp_host = smtp.example.com
smtp_port = 465
imap_host = imap.example.com
imap_port = 993
inbox = INBOX
```

`address` und `username` bezeichnen das Konto des Geraets. An `recipient`
gehen Fernwartungsdateien und Nutzungsberichte; nur exakt diese Adresse wird
zugleich als Absender fuer Upload-Mails akzeptiert. Die echten Werte bleiben
ausschliesslich in dieser lokalen, nicht versionierten Datei. Bei einer
bestehenden Installation ohne `recipient` wird aus Kompatibilitaetsgruenden
der Wert von `address` verwendet.

Wichtig:

- `rapidocr` plus `onnxruntime` sind fuer den Hauptpfad noetig
- `Tesseract` bleibt Fallback und Vergleich
- `PaddleOCR` ist auf dem Raspberry Pi derzeit kein belastbarer Produktpfad
- fuer automatische Zusammenfassungen werden dieselben Google-Cloud-
  Zugangsdaten wie fuer den aktuellen TTS-Pfad verwendet (`ADC` /
  Service-Account / `gcloud auth application-default login`)
- `target-pages` wird mit `250` Woertern pro Textseite in eine konkrete
  Wortzielgrenze umgerechnet; `0.5` bedeutet somit ein Ziel von `125` Woertern
- Gemini erhaelt ein grosszuegiges technisches Tokenbudget, damit interne
  Thinking-Tokens die sichtbare Antwort nicht vorzeitig abschneiden
- liegt die erste Antwort mehr als zehn Prozent ueber der Wortgrenze, folgt
  automatisch ein eigener Kuerzungsdurchlauf
- nur eine nicht wegen des Tokenlimits abgebrochene Gemini-Antwort wird mit
  `generation_complete=true` gespeichert; alte Summary-Dateien ohne diesen
  Merker werden beim naechsten Aufruf einmalig neu erzeugt
- auf dem Raspberry Pi muss `/etc/asound.conf` ein `plug`-PCM namens `default`
  auf `hw:CARD=MAX98357A,DEV=0` legen; sonst kann `aplay` versehentlich HDMI
  oeffnen und mit `Unknown error 524` abbrechen
- vollstaendige Einrichtung und Diagnose:
  [docs/RASPBERRY_PI_SETUP.md](docs/RASPBERRY_PI_SETUP.md)

## Schnellstart

### Manueller Pi-Referenzlauf fuer Capture und OCR

```bash
cd ~/src/abr
source .venv/bin/activate
python hardware/capture_double_page.py --no-denoise
python hardware/run_rapidocr.py \
  --ocr-dir captures/latest/ocr \
  --output-dir runs/latest_rapidocr \
  --orientation-mode off \
  --overlay
```

### Voller Runtime-Dienst auf dem Pi

Fuer kurze manuelle Tests kann die Runtime weiterhin direkt gestartet
werden. Im Dauerbetrieb wird der SSH-unabhaengige systemd-Dienst
`abr-control-panel.service` verwendet; Installation, Logs, Neustarttest und
Fehlersuche stehen in
[docs/SYSTEMD_CONTROL_PANEL_SERVICE.md](docs/SYSTEMD_CONTROL_PANEL_SERVICE.md).

```bash
cd ~/src/abr
source .venv/bin/activate
python hardware/control_panel_service.py \
  --gpio-backend auto \
  --job-mode capture-ocr \
  --library-root library \
  --nfc-mode gateway \
  --page-tts-speed 0.85 \
  --chapter-summary-target-pages 1.5 \
  --book-summary-target-pages 1.5
```

### Separater Neural2-H-Test

Der bestehende produktive Google-Pfad bleibt unveraendert:

- Backend `google`
- Stimme `de-DE-Standard-H`
- ohne weiteren Parameter weiterhin der Default

Neural2-H ist als eigener Opt-in-Pfad gekapselt und wird nur mit diesem
Zusatz aktiviert:

```bash
python hardware/control_panel_service.py \
  --gpio-backend auto \
  --job-mode capture-ocr \
  --library-root library \
  --nfc-mode gateway \
  --page-tts-backend google-neural2 \
  --page-tts-speed 0.85
```

Rueckkehr zum bisherigen Stand:

```bash
--page-tts-backend google
```

Oder den Parameter ganz weglassen. Optional kann im Neural2-Testpfad eine
andere Neural2-Stimme mit `--google-neural2-voice-name` gewaehlt werden;
Standard ist `de-DE-Neural2-H`.

### Standard-H mit erweiterter SSML-Aufbereitung

Der optionale Pfad `google-standard-enhanced` verwendet weiterhin
`de-DE-Standard-H` und dasselbe Google-Cloud-TTS-Backend. Nur die
Textaufbereitung ist erweitert: Absätze und Sätze werden strukturiert,
Kapitel behalten ihre lange Pause und kurze Überschriften werden moderat
hervorgehoben und vom Folgetext abgesetzt. Bei Fragen wird versuchsweise das
vollständige letzte Wort um `+3st` angehoben. Der Renderer prüft, dass keine
gesprochenen Wörter verändert wurden; andernfalls verwendet er automatisch
die bisherige SSML-Aufbereitung. Nach Saetzen innerhalb eines Absatzes wird
eine Pause von `900ms` gesetzt; nach dem letzten Satz jedes Absatzes sind es
stattdessen `2000ms`.
Die Absatzgrenzen stammen aus den `layout_blocks` des OCR-Reports und werden
beim Page-Ingest als Leerzeilen in `speak_text` übernommen. Als Fallback für
bereits gespeicherte Seiten gilt im Enhanced-Renderer außerdem ein einfacher
Zeilenumbruch nach `.` oder `?` als Absatzende. Ein direkt folgendes
schließendes Anführungszeichen wird dabei berücksichtigt.
Folgt auf einen vollstaendig eingerahmten Dialogsatz in `"..."`, `»...«` oder
`„...“` ein neuer Absatz, wird diese konkrete Absatzgrenze fuer die
Audioausgabe wie eine normale Satzgrenze behandelt: Es gelten `900ms` statt
`2000ms` Pause. Die gespeicherten Absatzdaten bleiben dabei erhalten.

Aktivierung:

```bash
python hardware/control_panel_service.py \
  --gpio-backend auto \
  --job-mode capture-ocr \
  --library-root library \
  --nfc-mode gateway \
  --page-tts-backend google-standard-enhanced \
  --page-tts-speed 0.9
```

Der unveränderte Standard-H-Pfad bleibt mit
`--page-tts-backend google` beziehungsweise ohne den Schalter verfügbar.

### Kontrolle der Blaetterrichtung und wiederholter Seiten

Die Runtime merkt sich pro Buch die Seitenzahlen der zuletzt zur Wiedergabe
angenommenen Doppelseite:

- ueberschneidet sich ein neuer Scan mit diesen Seitenzahlen, wird
  `system_audio/messages/<Sprache>/repeat_page.wav` abgespielt und die Seitenausgabe
  dieses Scans abgebrochen
- liegt die kleinste neue Seitenzahl unter der kleinsten zuletzt
  vorgelesenen Seitenzahl, wird
  `system_audio/messages/<Sprache>/wrong_direction.wav` abgespielt und die
  Seitenausgabe dieses Scans abgebrochen
- der unmittelbar folgende neue Scan darf die jeweils beanstandete
  Bedingung einmal passieren; der zugehoerige Merker wird dabei
  zurueckgesetzt
- trifft nach einer Warnung noch das rechte Teilergebnis desselben Scans
  ein, wird auch dieses nicht vorgelesen
- Scans ohne erkannte Seitenzahl werden ohne diese beiden Pruefungen
  ausgegeben

Die Merker und die zuletzt vorgelesenen Seiten werden getrennt pro Buch
verwaltet und beim Loeschen eines Buches entfernt.
Die beiden Seitenfolge-Hinweise werden direkt im Ingest-Ablauf abgespielt,
nicht ueber die allgemeine asynchrone Systemaudio-Warteschlange. Im
Runtime-Log erscheinen Start und erfolgreicher Abschluss; bei einer
fehlenden WAV-Datei wird der konkrete Pfad als Fehler ausgegeben.
Im inkrementellen Capture-Pfad wartet der Runner nach OCR links auf das
zugehoerige Page-Ingest-Ergebnis. Loest dieses eine Warnung aus, wird der
Foreground-Job abgebrochen, bevor Bildvorbereitung und OCR rechts beginnen.
Nach Abschluss der Warnung kehrt die Runtime ueber das normale
`CANCELLED`-Ereignis in `IDLE` zurueck.

### Lange Zusammenfassungen

Kapitel- und Buchzusammenfassungen werden vor Google TTS anhand vollstaendiger
Saetze in mehrere Audioteile zerlegt, wenn die gerenderte Eingabe sonst zu
gross wuerde. Fuer Zusammenfassungen bleiben pro Teil inklusive SSML maximal
`900` Byte; die allgemeinere Google-Sicherheitsgrenze liegt bei `3800` Byte.
Die Teile laufen ueber dieselbe Audio-Queue und werden in Reihenfolge
vorgelesen. Im Log steht die Anzahl der erzeugten Teile; die einzelnen
Labels tragen den Zusatz `1/N`, `2/N` usw. Kurze Zusammenfassungen bleiben
unveraendert eine einzelne TTS-Anfrage.

Die vorproduzierte Summary-Ansage und das erste `bing` werden vor dem
Summary-Job synchron abgespielt. Heartbeats, die nach Aktivierung der
Summary-Audio noch in der Queue liegen, werden verworfen. Dadurch kann kein
verspaetetes `bing` mehr nach der Zusammenfassung erklingen.

Die Cache-Gültigkeit von `book_so_far_summary.json` berücksichtigt neben den
Kapitel-IDs einen SHA-256-Fingerabdruck aus Inhalt und Aktualisierungszeit
aller Kapitelzusammenfassungen. Dadurch wird eine alte kurze
Buchzusammenfassung neu erzeugt, sobald ihre Quellen korrigiert oder
erweitert wurden. Alte Buch-Summary-Dateien ohne Fingerabdruck werden beim
nächsten Aufruf einmalig erneuert.

Kapitel- und Buchzusammenfassungen folgen außerdem dem aktiven Sprachprofil:
Deutsch verwendet weiterhin die bisherigen deutschen Prompts, Englisch
verwendet U.S.-englische Prompts. Persistente Summary-Dateien speichern die
Sprache unter `metadata.language`. Ein anderssprachiger Cache wird neu erzeugt;
alte Cachedateien ohne Sprachfeld gelten kompatibel als Deutsch.

### Separater Gemini-2.5-Flash-TTS-Test

Gemini TTS ist ebenfalls nur als eigener Opt-in-Pfad aktiv:

```bash
python hardware/control_panel_service.py \
  --gpio-backend auto \
  --job-mode capture-ocr \
  --library-root library \
  --nfc-mode gateway \
  --page-tts-backend google-gemini-flash \
  --page-tts-speed 0.85
```

Standardwerte dieses Versuchspfads:

- Modell `gemini-2.5-flash-tts`
- Stimme `Charon`
- eigener deutscher Hoerbuch-Prompt
- Klartexteingabe statt SSML; Pausen und Vortragsstil werden ueber den Prompt
  gesteuert

Optionale Anpassung:

```bash
--google-gemini-flash-voice-name Charon
--google-gemini-flash-prompt "Lies ruhig und natuerlich wie ein Hoerbuchsprecher."
```

Google begrenzt bei Gemini TTS Text und Prompt jeweils auf `4000` Byte. Der
Backendpfad prueft dieses Limit und meldet eine klare Fehlermeldung, statt
Text unbemerkt abzuschneiden.

Rueckkehr zum bisherigen produktiven Pfad:

```bash
--page-tts-backend google
```

Oder `--page-tts-backend` weglassen.

### Offline-Ingest eines vorhandenen OCR-Reports

```bash
cd ~/src/abr
source .venv/bin/activate
python hardware/page_ingest_debug.py \
  --library-root library \
  --book-tag-id TESTBOOK \
  --report-path captures/scan_xxx/ocr_text/report.json
```

## Systemhinweise erzeugen

Tool:

- [hardware/generate_audio_message.py](hardware/generate_audio_message.py)

Beispiel:

```bash
python hardware/generate_audio_message.py \
  --ssml \
  --output-root ~/tmp_audio_export/de \
  fehler \
  '<speak>Fehler.<break time="700ms"/>Bitte erneut versuchen.</speak>'
```

Empfehlung:

- auf dem Raspi fuer neu erzeugte Warnhinweise `--output-root` ausserhalb des
  Repo-Pfads verwenden
- danach auf den Mac kopieren und dort erst in den passenden Sprachordner
  `system_audio/messages/de/` oder `system_audio/messages/en/` verschieben

## Wichtige Doku

- [docs_DE/CHAT_HANDOVER.md](docs_DE/CHAT_HANDOVER.md)
- [docs_DE/LANGUAGE_PROFILES.md](docs_DE/LANGUAGE_PROFILES.md)
- [docs_DE/CONTROL_RUNTIME_ARCHITECTURE.md](docs_DE/CONTROL_RUNTIME_ARCHITECTURE.md)
- [docs_DE/BOOK_RUNTIME_DATA_ARCHITECTURE.md](docs_DE/BOOK_RUNTIME_DATA_ARCHITECTURE.md)
- [docs_DE/SOFTWARE_STRUCTURE.md](docs_DE/SOFTWARE_STRUCTURE.md)
- [docs_DE/WIFI_PROFILES.md](docs_DE/WIFI_PROFILES.md)
- [docs_DE/REMOTE_MAINTENANCE_EMAIL.md](docs_DE/REMOTE_MAINTENANCE_EMAIL.md)
- [hardware/README.md](hardware/README.md)

## Lizenz

Der Accessible Book Reader ist ein Open-Source-/Open-Hardware-Projekt mit
starkem Copyleft. Wegen der unterschiedlichen Arten von Projektmaterial gilt
ein klar abgegrenztes Mehrfachlizenzmodell:

- eigener Software- und Firmwarecode: `GPL-3.0-or-later`
- eigene Elektronik-, Mechanik- und sonstige Hardwaredesigns:
  `CERN-OHL-S-2.0`
- Dokumentation und eindeutig eigene Medien: `CC-BY-SA-4.0`
- Fremdbibliotheken: unveraendert unter ihrer jeweiligen Originallizenz

Die mit Google Cloud Text-to-Speech erzeugten Systemansagen enthalten einen
eigenen [Herkunfts- und Nutzungshinweis](system_audio/messages/README.md).

Die GPL und CERN-OHL-S erlauben auch kommerzielle Nutzung, verlangen bei der
Weitergabe abgeleiteter Software beziehungsweise Hardware aber die jeweils
vorgesehene Bereitstellung des vollstaendigen Quellmaterials unter den
Copyleft-Bedingungen. Eine allgemeine Ausnahme fuer geschlossene kommerzielle
Weiterentwicklungen besteht nicht.

Die verbindliche Abgrenzung, Ausnahmen fuer Fremdcode und Hinweise zu nicht
mitlizenzierten Drittmaterialien stehen in [LICENSE.md](LICENSE.md); die
vollstaendigen Lizenztexte liegen unter [`LICENSES/`](LICENSES/). Hinweise zu
eingebundenem Fremdcode stehen in
[THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md). Fuer
Beitraege gelten [CONTRIBUTING.md](CONTRIBUTING.md) und die
[Contributor License Agreement](CLA.md). Die Contributor-Vereinbarung erhaelt
das Eigentum der Beitragenden, erlaubt dem Projektinhaber aber zusaetzlich eine
parallele kommerzielle Lizenzierung fuer spaetere Firmenkooperationen.
Firmenkooperationen, die von diesen oeffentlichen Lizenzen abweichen sollen,
erfordern einen separaten Entwicklungs- und Lizenzvertrag mit den jeweiligen
Rechteinhabern.

Es wurde keine Patent- oder Freedom-to-Operate-Recherche durchgefuehrt. Die
Lizenzen koennen nur Rechte einraeumen, ueber die der jeweilige Lizenzgeber
verfuegen darf; sie geben keine Zusicherung, dass Herstellung, Nutzung oder
Vertrieb keine Rechte Dritter beruehren. Der vollstaendige Hinweis und die
besondere Abgrenzung zwischen privatem Nachbau und kommerzieller Nutzung
stehen in [PATENT_NOTICE.md](PATENT_NOTICE.md).
