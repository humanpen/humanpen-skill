# humanpen-skill

[![License](https://img.shields.io/badge/license-Apache--2.0-blue.svg)](https://github.com/humanpen/humanpen-skill/blob/master/LICENSE)
[![Agent Skill](https://img.shields.io/badge/Agent_Skills-open_standard-6E56CF.svg)](https://agentskills.io)
[![Python](https://img.shields.io/badge/python-%3E%3D3.8-3776AB.svg)](https://python.org)

[English](https://github.com/humanpen/humanpen-skill/blob/master/README.md) · [简体中文](https://github.com/humanpen/humanpen-skill/blob/master/README.zh-CN.md) · [日本語](https://github.com/humanpen/humanpen-skill/blob/master/README.ja.md) · [한국어](https://github.com/humanpen/humanpen-skill/blob/master/README.ko.md) · [Español](https://github.com/humanpen/humanpen-skill/blob/master/README.es.md) · [Français](https://github.com/humanpen/humanpen-skill/blob/master/README.fr.md) · [Deutsch](https://github.com/humanpen/humanpen-skill/blob/master/README.de.md) · [Português](https://github.com/humanpen/humanpen-skill/blob/master/README.pt.md) · Italiano · [العربية](https://github.com/humanpen/humanpen-skill/blob/master/README.ar.md)

[Sito web](https://humanpen.net) · [Prezzi](https://humanpen.net/pricing) · [Documentazione per sviluppatori](https://humanpen.net/developers)

> **Parole chiave:** ai humanizer, agent skill, rilevamento ia turnitin, ridurre punteggio ia, umanizzare testo ia, aggirare rilevamento ia, umanizzatore ia docx, riscrittura contenuti ia, strumento scrittura ia, claude code skill, codex skill, report ia ithenticate, turnitin ai detection, humanize ai text

**Umanizza ciò che è segnalato. Preserva tutto il resto.** Una [Agent Skill](https://agentskills.io) per [HumanPen](https://humanpen.net) — un umanizzatore IA a livello di documento in grado di umanizzare un intero file, riscrivere solo i passaggi selezionati dall'utente o intervenire automaticamente sul testo evidenziato da un report di rilevamento IA Turnitin / iThenticate, modificando file `.docx` / `.pptx` direttamente sul posto mantenendo intatti formattazione, tabelle, immagini, citazioni e formule. Inoltre converte le citazioni tra 12 stili, sintetizza i testi rispettando un budget di parole e traduce tra 12 lingue.

## Funzionalità

- **Riscrittura selettiva da report di rilevamento** — importa un AI Writing Report di Turnitin / iThenticate per individuare con precisione i passaggi segnalati; il contenuto non segnalato non viene mai toccato
- **Stesso formato in ingresso e in uscita** — un DOCX ritorna come DOCX, un PPTX come PPTX; formattazione, tabelle, immagini e formule restano intatte e il risultato rimane completamente modificabile
- **Struttura accademica preservata** — citazioni nel testo, bibliografie, note a piè di pagina, campi sommario (TOC), riferimenti incrociati, numerazione delle figure, equazioni e formattazioni speciali sono trattati come oggetti protetti
- **Nessuna introduzione di errori** — ristruttura significato e sintassi per variare l'espressione; non introduce mai errori grammaticali, refusi ortografici o frasi artificiali per eludere i rilevatori
- **Documenti completi** — nessun limite di parole per singolo input; un file può raggiungere i 100 MB, senza dover spezzare il testo in riquadri
- **Seconda passata gratuita** — il testo risulta ancora segnalato? Riumanizza gratis caricando un nuovo report finché la percentuale IA non scende a `*` o 0%
- **Controllo del numero di parole (sperimentale)** — imposta un intervallo min/max di parole per mantenere l'output entro la lunghezza desiderata
- **Paghi solo ciò che riscrivi** — la tariffazione si basa sulle parole effettivamente modificate, non sull'intero documento; i job falliti o annullati non costano nulla e i crediti non scadono mai
- **Nessuna dipendenza da installare** — un solo script Python, solo libreria standard, Python 3.8+

## Ottenere una chiave

Registrati su <https://humanpen.net> e genera una chiave su
<https://humanpen.net/settings/api-keys>. I nuovi account includono crediti
gratuiti, sufficienti per elaborare un documento e verificare il risultato.

```bash
export HUMANPEN_API_KEY=hp_your_key
```

Oppure copia `.env.example` in `.env` in questa directory — è ignorato da Git.

## Installazione

<details open>
<summary><b>Claude Code</b> (plugin)</summary>

```
/plugin marketplace add humanpen/humanpen-skill
/plugin install humanpen@humanpen
```
</details>

<details>
<summary><b>Claude Code</b> (manuale)</summary>

```bash
git clone https://github.com/humanpen/humanpen-skill ~/.claude/skills/humanpen
```

Preferisci installarla per un singolo progetto? Clona il repository in `.claude/skills/humanpen` dentro il repo.
</details>

<details>
<summary><b>OpenAI Codex</b></summary>

```bash
git clone https://github.com/humanpen/humanpen-skill ~/.agents/skills/humanpen
```

Codex legge anche `.agents/skills/` all'interno di un repository, se preferisci
limitarne la visibilità a un solo progetto.
</details>

<details>
<summary><b>CodeBuddy / WorkBuddy</b></summary>

```bash
git clone https://github.com/humanpen/humanpen-skill ~/.codebuddy/skills/humanpen
```

Installazione a livello di progetto: clona in `.codebuddy/skills/humanpen` nella root del progetto.
</details>

<details>
<summary><b>Cursor, Gemini CLI, OpenCode, Copilot, Goose, Amp, Kiro e oltre 35 altri client</b></summary>

È una semplice [Agent Skill](https://agentskills.io): una cartella contenente un
file `SKILL.md`. Ogni client che implementa lo standard carica la stessa
cartella — cambia soltanto la directory scansionata, documentata da ciascun
strumento. Clona il repository in quella directory per completare l'installazione.

```bash
git clone https://github.com/humanpen/humanpen-skill
```
</details>

Preferisci un server MCP? [humanpen-mcp](https://github.com/humanpen/humanpen-mcp)
offre le stesse operazioni come strumenti MCP e funziona anche su Cursor, Windsurf,
Cline, OpenCode e Claude Desktop.

## Comandi

```bash
# Riduce i segnali di rilevamento IA. --strategy: balanced | aggressive
python3 scripts/humanpen.py humanize paper.docx --strategy balanced

# Riscrive solo i passaggi segnalati da un report di rilevamento
python3 scripts/humanpen.py humanize paper.docx --report turnitin.pdf

# Oppure solo i passaggi scelti da te: una lista JSON con i relativi testi esatti
python3 scripts/humanpen.py humanize paper.docx --segments-file passages.json

# Vincola la lunghezza (SPERIMENTALE: limitare il numero di parole riduce l'efficacia dell'abbattimento del tasso IA).
# Intero documento (--min-words/--max-words), oppure limiti per singolo passaggio sui
# passaggi segnalati di un report (`report` stampa testo e parole di ciascun segmento -> budgets.json):
python3 scripts/humanpen.py humanize paper.docx --min-words 1500 --max-words 1800
python3 scripts/humanpen.py humanize paper.docx --report turnitin.pdf --segments-file budgets.json

# Continua GRATIS un job completato (una volta per job): riesegui i passaggi
# ancora segnalati utilizzando un nuovo report generato sul risultato di quel job
python3 scripts/humanpen.py free-rehumanize <job_id> --report new-turnitin.pdf

# Converte citazioni e bibliografia in un unico stile
python3 scripts/humanpen.py fix-citations paper.docx --style apa7

# Riduce a un budget di parole, oppure solo i passaggi scelti, ciascuno con il proprio budget
# ([{"text": ..., "max_words": N}]). --mode delete elimina intere frasi a basso
# valore informativo mantenendo invariato tutto il resto (predefinito: rewrite)
python3 scripts/humanpen.py condense paper.docx --max-words 4000
python3 scripts/humanpen.py condense paper.docx --segments-file budgets.json --mode delete

# Traduce mantenendo il layout
python3 scripts/humanpen.py translate paper.docx --to zh

# Legge un report Turnitin/iThenticate: % IA complessiva e passaggi segnalati
python3 scripts/humanpen.py report turnitin.pdf

# Stato di un job in esecuzione e saldo disponibile
python3 scripts/humanpen.py status <job_id> --download paper.docx
python3 scripts/humanpen.py balance

# I tuoi job; annulla un job in coda o in esecuzione (i crediti vengono restituiti);
# riesegui un job fallito o annullato (consuma crediti)
python3 scripts/humanpen.py jobs --type humanize
python3 scripts/humanpen.py cancel <job_id>
python3 scripts/humanpen.py retry <job_id> --download paper.docx
```

Al termine, il job stampa un JSON con `output` (percorso del file salvato) e
`credits_charged` (costo sostenuto). `--help` su qualsiasi comando elenca le
opzioni disponibili.

Stili di citazione: APA 7, MLA 9, Harvard, Chicago (entrambi), IEEE, Vancouver,
GB/T 7714, AMA, ACS, OSCOLA. La traduzione supporta 12 lingue.

## Progetti di ricerca

Oltre ai documenti, la stessa chiave consente di affidare un'intera attività di ricerca, analisi dati o scrittura agli agenti cloud di HumanPen
— gli stessi progetti della pagina **Start a project**: definiscono i dettagli della richiesta con te, propongono un piano, svolgono il
lavoro, lo fanno revisionare e consegnano i file. Crea la chiave selezionando l'opzione **Research projects**.

```bash
# Avvia: carica i file di input, invia la richiesta; stampa project_id e after_seq
python3 scripts/humanpen.py project start "What drives churn? A 1,500-word report with the code." --file sales.csv

# Attende finché non richiede il tuo intervento (domande, piano da confermare) o è completato
python3 scripts/humanpen.py project wait <project_id> --after <after_seq>

# Risponde, conferma il piano mostrato o esegue un'altra azione consentita
python3 scripts/humanpen.py project act <project_id> confirm_plan --spec-version 1

# Scarica la consegna in formato zip; richiedi modifiche con un messaggio (un nuovo ciclo)
python3 scripts/humanpen.py project download <project_id> -o out/
python3 scripts/humanpen.py project message <project_id> "Add a section on pricing."

# Assegna un nome con --title all'avvio oppure rinominalo in qualsiasi momento
python3 scripts/humanpen.py project rename <project_id> "Churn drivers, Q3"

# Elenca i tuoi progetti dal più recente; elimina un progetto con file e consegne (azione irreversibile)
python3 scripts/humanpen.py project list
python3 scripts/humanpen.py project delete <project_id>
```

La conferma del piano avvia il lavoro a pagamento, fatturato in base al consumo effettivo senza alcun importo fisso anticipato. Per eseguire il progetto in modalità non presidiata, avvialo indicando un tetto massimo di spesa:
`--max-credits 20000 --auto-confirm --answer-recommended` conferma automaticamente i piani compatibili e risponde con
le opzioni consigliate, senza mai superare tale limite per l'intero progetto.

## Due cose utili da sapere

**I job richiedono minuti.** Il comando attende stampando l'avanzamento su stderr.
Interromperlo non annulla il job — `status <job_id>` ne riprende il monitoraggio.

**`ai_percent` può essere `null`, e di solito è una buona notizia.** Turnitin
stampa `*` invece di un numero ogni volta che il contenuto IA scende **sotto il
20%**: non quantifica quella fascia perché il tasso di falsi positivi è troppo
elevato. Pertanto `null` significa "sotto il 20% e Turnitin non fornisce altri
dettagli", mai "0%" e mai "nessun risultato".

## Domande frequenti

**Riuscirà ad abbassare il punteggio IA su Turnitin?**
Di norma scende sotto il 20% in un solo passaggio con `balanced`, la soglia sotto
la quale Turnitin mostra `*` invece di un numero. Se non basta, rielabora il
risultato ottenuto insieme al nuovo report: verranno riscritti soltanto i
passaggi ancora segnalati.

**Funziona anche con iThenticate?**
Sì: puoi passare qualsiasi dei due report. Il formato viene rilevato automaticamente
dal file.

**Il mio documento viene inviato al modello?**
No. Il file viene caricato sul server e il comando stampa un percorso.
Un articolo di 40 pagine non consuma token nel contesto del modello.

## Link utili

- [Documentazione API](https://api.humanpen.net/v1/docs.md) ·
  [Schema OpenAPI](https://api.humanpen.net/v1/openapi.json)
- [humanpen-mcp](https://github.com/humanpen/humanpen-mcp) — le stesse
  operazioni sotto forma di server MCP
- [humanpen.net](https://humanpen.net)

Apache-2.0
