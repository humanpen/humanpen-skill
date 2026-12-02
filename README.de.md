# humanpen-skill

[![License](https://img.shields.io/badge/license-Apache--2.0-blue.svg)](https://github.com/humanpen/humanpen-skill/blob/master/LICENSE)
[![Agent Skill](https://img.shields.io/badge/Agent_Skills-open_standard-6E56CF.svg)](https://agentskills.io)
[![Python](https://img.shields.io/badge/python-%3E%3D3.8-3776AB.svg)](https://python.org)

[English](https://github.com/humanpen/humanpen-skill/blob/master/README.md) · [简体中文](https://github.com/humanpen/humanpen-skill/blob/master/README.zh-CN.md) · [日本語](https://github.com/humanpen/humanpen-skill/blob/master/README.ja.md) · [한국어](https://github.com/humanpen/humanpen-skill/blob/master/README.ko.md) · [Español](https://github.com/humanpen/humanpen-skill/blob/master/README.es.md) · [Français](https://github.com/humanpen/humanpen-skill/blob/master/README.fr.md) · Deutsch · [Português](https://github.com/humanpen/humanpen-skill/blob/master/README.pt.md) · [Italiano](https://github.com/humanpen/humanpen-skill/blob/master/README.it.md) · [العربية](https://github.com/humanpen/humanpen-skill/blob/master/README.ar.md)

[Website](https://humanpen.net) · [Preise](https://humanpen.net/pricing) · [Entwickler-Dokumentation](https://humanpen.net/developers)

> **Keywords:** AI Humanizer, Agent Skill, KI-Text humanisieren, Turnitin KI-Erkennung, Turnitin AI Detection, KI-Score senken, KI-Texte umschreiben, KI-Erkennung umgehen, DOCX AI Humanizer, KI-Schreibwerkzeug, Claude Code Skill, Codex Skill, iThenticate KI-Bericht

**Nur Markiertes humanisieren. Den Rest unangetastet lassen.** Ein [Agent Skill](https://agentskills.io) für [HumanPen](https://humanpen.net) — ein dokumentbasierter AI Humanizer, der wahlweise ein gesamtes Dokument überarbeitet, gezielt ausgewählte Textpassagen umschreibt oder automatisch die in einem Turnitin- / iThenticate-KI-Prüfbericht markierten Stellen ansteuert. Dabei werden `.docx`- und `.pptx`-Dateien direkt bearbeitet, während Formatierungen, Tabellen, Bilder, Zitationen und Formeln erhalten bleiben. Konvertiert zudem Zitationen zwischen 12 Stilen, kürzt Texte auf ein Wortbudget und übersetzt zwischen 12 Sprachen.

## Funktionen

- **Selektives Umschreiben per Prüfbericht** — importiere einen Turnitin- / iThenticate-AI-Writing-Report, um markierte Passagen präzise anzusteuern; unmarkierte Inhalte werden nicht angerührt
- **Format rein, Format raus** — aus einer DOCX wird wieder eine DOCX, aus einer PPTX eine PPTX; Formatierungen, Tabellen, Bilder und Formeln bleiben intakt und das Ergebnis vollständig editierbar
- **Wissenschaftliche Struktur geschützt** — Fließtext-Zitationen, Literaturverzeichnisse, Fußnoten, Inhaltsverzeichnis-Felder (TOC), Querverweise, Abbildungsnummerierungen, Gleichungen und Sonderformatierungen werden als geschützte Objekte behandelt
- **Keine absichtlichen Fehler** — strukturiert Bedeutung und Syntax neu, um den Ausdruck zu verändern; baut niemals Grammatikfehler, Tippfehler oder holprige Sätze als Umgehungsstrategie ein
- **Dokumente in voller Länge** — kein Wortlimit pro Eingabe; einzelne Dateien bis zu 100 MB, kein Zerstückeln in einzelne Textfelder
- **Kostenlos nachbessern** — noch Stellen markiert? Mit einem frischen Prüfbericht kostenlos erneut humanisieren, bis die KI-Quote auf `*` oder 0 % sinkt
- **Wortzahl-Steuerung (experimentell)** — Min-/Max-Wortbereich festlegen, um die Ausgabe innerhalb einer Ziellänge zu halten
- **Bezahlung pro Umschreibung** — abgerechnet werden nur tatsächlich geänderte Wörter, nicht das gesamte Dokument; fehlgeschlagene und abgebrochene Aufträge kosten nichts; Credits verfallen nie
- **Keine Installation nötig** — ein einzelnes Python-Skript, nur Standardbibliothek, Python 3.8+

## API-Key besorgen

Registriere dich unter <https://humanpen.net> und erstelle einen Key unter
<https://humanpen.net/settings/api-keys>. Neue Konten erhalten ein kostenloses
Startguthaben — genug, um ein Dokument durchlaufen zu lassen und das Ergebnis zu prüfen.

```bash
export HUMANPEN_API_KEY=hp_your_key
```

Oder kopiere `.env.example` nach `.env` in diesem Verzeichnis — die Datei steht in `.gitignore`.

## Installation

<details open>
<summary><b>Claude Code</b> (Plugin)</summary>

```
/plugin marketplace add humanpen/humanpen-skill
/plugin install humanpen@humanpen
```
</details>

<details>
<summary><b>Claude Code</b> (manuell)</summary>

```bash
git clone https://github.com/humanpen/humanpen-skill ~/.claude/skills/humanpen
```

Lieber projektbezogen? Dann klone in `.claude/skills/humanpen` innerhalb deines Repositories.
</details>

<details>
<summary><b>OpenAI Codex</b></summary>

```bash
git clone https://github.com/humanpen/humanpen-skill ~/.agents/skills/humanpen
```

Codex liest außerdem `.agents/skills/` innerhalb eines Repositories, falls du den Skill auf ein einzelnes Projekt beschränken möchtest.
</details>

<details>
<summary><b>CodeBuddy / WorkBuddy</b></summary>

```bash
git clone https://github.com/humanpen/humanpen-skill ~/.codebuddy/skills/humanpen
```

Projektbezogen: klone in `.codebuddy/skills/humanpen` im Projekt-Root.
</details>

<details>
<summary><b>Cursor, Gemini CLI, OpenCode, Copilot, Goose, Amp, Kiro und 35+ weitere</b></summary>

Dies ist ein standardkonformer [Agent Skill](https://agentskills.io): ein Ordner mit einer `SKILL.md`-Datei darin. Jeder Client, der den Standard unterstützt, lädt denselben Ordner — lediglich der gesuchte Verzeichnispfad unterscheidet sich und ist beim jeweiligen Client dokumentiert. Klone das Repository einfach in dieses Verzeichnis, und der Skill ist installiert.

```bash
git clone https://github.com/humanpen/humanpen-skill
```
</details>

Lieber ein MCP-Server? [humanpen-mcp](https://github.com/humanpen/humanpen-mcp)
bietet dieselben Funktionen als MCP-Tools und läuft ebenso in Cursor, Windsurf,
Cline, OpenCode und Claude Desktop.

## Befehle

```bash
# KI-Erkennungssignale senken. --strategy: balanced | aggressive
python3 scripts/humanpen.py humanize paper.docx --strategy balanced

# Nur die Passagen umschreiben, die ein Prüfbericht markiert hat
python3 scripts/humanpen.py humanize paper.docx --report turnitin.pdf

# Oder nur selbst gewählte Passagen: eine JSON-Liste mit den exakten Texten
python3 scripts/humanpen.py humanize paper.docx --segments-file passages.json

# Länge begrenzen (EXPERIMENTELL – ein Wortlimit schwächt die Senkung der KI-Quote ab).
# Gesamtes Dokument (--min-words/--max-words) oder Grenzwerte pro Passage aus den
# markierten Stellen eines Berichts (`report` gibt Text und Wortzahl jedes Segments aus -> budgets.json):
python3 scripts/humanpen.py humanize paper.docx --min-words 1500 --max-words 1800
python3 scripts/humanpen.py humanize paper.docx --report turnitin.pdf --segments-file budgets.json

# Abgeschlossenen Auftrag KOSTENLOS fortsetzen (einmal pro Auftrag): noch markierte
# Passagen mit einem neuen Bericht für das bisherige Ergebnis erneut verarbeiten
python3 scripts/humanpen.py free-rehumanize <job_id> --report new-turnitin.pdf

# Zitationen und Literaturverzeichnis in einen Stil umwandeln
python3 scripts/humanpen.py fix-citations paper.docx --style apa7

# Auf ein Wortbudget kürzen oder nur ausgewählte Passagen mit je eigenem Budget
# ([{"text": ..., "max_words": N}]). --mode delete entfernt ganze unwichtige Sätze
# und behält jedes andere Wort wörtlich bei (Standard: rewrite)
python3 scripts/humanpen.py condense paper.docx --max-words 4000
python3 scripts/humanpen.py condense paper.docx --segments-file budgets.json --mode delete

# Layoutgetreu übersetzen
python3 scripts/humanpen.py translate paper.docx --to zh

# Turnitin-/iThenticate-Bericht auslesen: gesamte KI-Quote (%), markierte Passagen
python3 scripts/humanpen.py report turnitin.pdf

# Laufenden Auftrag prüfen und Credit-Guthaben abrufen
python3 scripts/humanpen.py status <job_id> --download paper.docx
python3 scripts/humanpen.py balance

# Eigene Aufträge anzeigen; wartenden oder laufenden Auftrag abbrechen (Credits werden
# erstattet); fehlgeschlagenen oder abgebrochenen Auftrag erneut starten (kostet Credits)
python3 scripts/humanpen.py jobs --type humanize
python3 scripts/humanpen.py cancel <job_id>
python3 scripts/humanpen.py retry <job_id> --download paper.docx
```

Ein abgeschlossener Auftrag gibt JSON mit `output` (Speicherpfad der Datei) und
`credits_charged` (abgerechnete Credits) aus. `--help` listet bei jedem Befehl alle Flags auf.

Zitationsstile: APA 7, MLA 9, Harvard, Chicago (beide Varianten), IEEE, Vancouver,
GB/T 7714, AMA, ACS, OSCOLA. Die Übersetzung unterstützt 12 Sprachen.

## Rechercheprojekte

Neben Dokumenten kann derselbe Key auch ganze Recherche-, Datenanalyse- oder Schreibaufgaben an die Cloud-Agenten von HumanPen übergeben
— die Projekte der Seite **Start a project**: Sie klären die Anforderungen mit dir, schlagen einen Plan vor, führen die Arbeit aus, lassen sie prüfen und liefern fertige Dateien. Erstelle dafür einen Key mit aktivierter Option **Research projects**.

```bash
# Starten: Eingabedateien hochladen, Anfrage senden; gibt project_id und after_seq aus
python3 scripts/humanpen.py project start "What drives churn? A 1,500-word report with the code." --file sales.csv

# Warten, bis eine Eingabe von dir benötigt wird (Fragen, Planbestätigung) oder das Projekt fertig ist
python3 scripts/humanpen.py project wait <project_id> --after <after_seq>

# Fragen beantworten, angezeigten Plan bestätigen oder eine andere erlaubte Aktion ausführen
python3 scripts/humanpen.py project act <project_id> confirm_plan --spec-version 1

# Lieferung als ZIP herunterladen; per Nachricht Änderungen anfordern (neue Runde)
python3 scripts/humanpen.py project download <project_id> -o out/
python3 scripts/humanpen.py project message <project_id> "Add a section on pricing."

# Beim Start mit --title benennen oder jederzeit umbenennen
python3 scripts/humanpen.py project rename <project_id> "Churn drivers, Q3"

# Eigene Projekte finden, neueste zuerst; eines samt Dateien und Lieferungen löschen (nicht rückgängig zu machen)
python3 scripts/humanpen.py project list
python3 scripts/humanpen.py project delete <project_id>
```

Mit dem Bestätigen eines Plans beginnt die kostenpflichtige Ausführung, abgerechnet nach tatsächlichem Verbrauch; es gibt keinen Vorab-Festpreis. Um das Projekt unbeaufsichtigt laufen zu lassen, starte es mit einem maximalen Budget, das du ausgeben möchtest: `--max-credits 20000 --auto-confirm --answer-recommended` bestätigt passende Pläne automatisch und wählt die empfohlenen Antworten, ohne dieses Limit für das gesamte Projekt je zu überschreiten.

## Zwei wichtige Hinweise

**Aufträge dauern Minuten.** Der Befehl wartet und schreibt den Fortschritt auf `stderr`.
Ein Abbruch im Terminal bricht den Auftrag nicht ab — `status <job_id>` greift ihn wieder auf.

**`ai_percent` kann `null` sein, und das ist meistens eine gute Nachricht.** Turnitin
gibt `*` statt einer Zahl aus, sobald der KI-Anteil **unter 20 %** liegt — diesen
Bereich quantifiziert Turnitin nicht, da dort zu viele Fehlalarme auftreten. `null`
bedeutet also „unter 20 %, und Turnitin macht dazu keine genauere Angabe“ — niemals
„0 %“ und niemals „kein Ergebnis“.

## Häufige Fragen

**Senkt das tatsächlich den Turnitin-KI-Score?**
Mit `balanced` meistens schon im ersten Durchgang unter 20 % — also unter die Schwelle,
ab der Turnitin `*` statt eines Prozentwerts anzeigt. Falls noch etwas übrig bleibt,
schicke das Ergebnis einfach mit dem neuen Bericht erneut durch; es werden nur die
weiterhin markierten Passagen umgeschrieben.

**Funktioniert es auch mit iThenticate?**
Ja — übergib einfach einen der beiden Berichte. Das Format wird direkt aus der Datei erkannt.

**Wird mein Dokument an das Sprachmodell gesendet?**
Nein. Das Skript lädt die Datei hoch und gibt nur einen Pfad aus. Ein 40-seitiges Paper
verbraucht keine Kontext-Tokens.

## Links

- [API-Dokumentation](https://api.humanpen.net/v1/docs.md) ·
  [OpenAPI-Schema](https://api.humanpen.net/v1/openapi.json)
- [humanpen-mcp](https://github.com/humanpen/humanpen-mcp) — dieselben
  Funktionen als MCP-Server
- [humanpen.net](https://humanpen.net)

Apache-2.0
