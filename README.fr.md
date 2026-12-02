# humanpen-skill

[![License](https://img.shields.io/badge/license-Apache--2.0-blue.svg)](https://github.com/humanpen/humanpen-skill/blob/master/LICENSE)
[![Agent Skill](https://img.shields.io/badge/Agent_Skills-open_standard-6E56CF.svg)](https://agentskills.io)
[![Python](https://img.shields.io/badge/python-%3E%3D3.8-3776AB.svg)](https://python.org)

[English](https://github.com/humanpen/humanpen-skill/blob/master/README.md) · [简体中文](https://github.com/humanpen/humanpen-skill/blob/master/README.zh-CN.md) · [日本語](https://github.com/humanpen/humanpen-skill/blob/master/README.ja.md) · [한국어](https://github.com/humanpen/humanpen-skill/blob/master/README.ko.md) · [Español](https://github.com/humanpen/humanpen-skill/blob/master/README.es.md) · Français · [Deutsch](https://github.com/humanpen/humanpen-skill/blob/master/README.de.md) · [Português](https://github.com/humanpen/humanpen-skill/blob/master/README.pt.md) · [Italiano](https://github.com/humanpen/humanpen-skill/blob/master/README.it.md) · [العربية](https://github.com/humanpen/humanpen-skill/blob/master/README.ar.md)

[Site web](https://humanpen.net) · [Tarifs](https://humanpen.net/pricing) · [Documentation développeur](https://humanpen.net/developers)

> **Mots-clés :** ai humanizer, agent skill, humaniseur de texte IA, détection IA Turnitin, réduire score IA, humaniser texte IA, contourner détection IA, humaniseur DOCX, réécriture de contenu IA, outil de rédaction IA, skill Claude Code, skill Codex, rapport IA iThenticate

**Humanisez ce qui est signalé. Préservez le reste.** Un [Agent Skill](https://agentskills.io) pour [HumanPen](https://humanpen.net) — un humaniseur IA à l'échelle du document entier capable d'humaniser un document complet, de réécrire uniquement les passages sélectionnés par l'utilisateur ou de cibler automatiquement le texte signalé par un rapport de détection IA Turnitin / iThenticate, en modifiant les fichiers `.docx` / `.pptx` sur place tout en préservant la mise en forme, les tableaux, les images, les citations et les formules. Permet également de convertir les citations entre 12 styles, de condenser selon un budget de mots et de traduire entre 12 langues.

## Fonctionnalités

- **Réécriture sélective selon le rapport de détection** — importez un rapport d'écriture IA Turnitin / iThenticate pour cibler précisément les passages signalés ; le contenu non signalé reste strictement intact
- **Format préservé de bout en bout** — un DOCX reste un DOCX, un PPTX reste un PPTX ; la mise en page, les tableaux, les images et les formules sont conservés intacts et le résultat demeure entièrement éditable
- **Structure académique protégée** — citations dans le texte, bibliographies, notes de bas de page, tables des matières, renvois, numérotation des figures, équations et mises en forme spéciales sont traités comme des objets protégés
- **Aucune injection d'erreurs** — restructure le sens et la syntaxe pour renouveler l'expression ; n'introduit jamais de fautes de grammaire, d'orthographe ni de tournures maladroites pour tromper les détecteurs
- **Documents complets** — aucune limite de mots par requête ; un fichier unique peut atteindre 100 Mo, sans découpage en zones de texte
- **Relances gratuites jusqu'au résultat** — encore des passages signalés ? Ré-humanisez gratuitement avec un nouveau rapport jusqu'à ce que le taux d'IA descende à `*` ou 0 %
- **Contrôle du nombre de mots (expérimental)** — définissez une plage min/max de mots pour maintenir le texte dans une longueur cible
- **Paiement à la réécriture** — facturé uniquement sur les mots réellement modifiés, pas sur l'ensemble du document ; les tâches échouées ou annulées ne coûtent rien ; les crédits n'expirent jamais
- **Rien à installer** — un seul script Python, bibliothèque standard uniquement, Python 3.8+

## Obtenir une clé

Inscrivez-vous sur <https://humanpen.net> et créez une clé sur
<https://humanpen.net/settings/api-keys>. Les nouveaux comptes démarrent avec des crédits gratuits,
suffisants pour traiter un document et évaluer le résultat.

```bash
export HUMANPEN_API_KEY=hp_your_key
```

Ou copiez `.env.example` vers `.env` dans ce répertoire — il est ignoré par git.

## Installation

<details open>
<summary><b>Claude Code</b> (plugin)</summary>

```
/plugin marketplace add humanpen/humanpen-skill
/plugin install humanpen@humanpen
```
</details>

<details>
<summary><b>Claude Code</b> (manuelle)</summary>

```bash
git clone https://github.com/humanpen/humanpen-skill ~/.claude/skills/humanpen
```

Vous préférez une portée limitée au projet ? Clonez dans `.claude/skills/humanpen` au sein du dépôt.
</details>

<details>
<summary><b>OpenAI Codex</b></summary>

```bash
git clone https://github.com/humanpen/humanpen-skill ~/.agents/skills/humanpen
```

Codex lit aussi `.agents/skills/` dans un dépôt, si vous préférez
le restreindre à un seul projet.
</details>

<details>
<summary><b>CodeBuddy / WorkBuddy</b></summary>

```bash
git clone https://github.com/humanpen/humanpen-skill ~/.codebuddy/skills/humanpen
```

Portée projet : clonez dans `.codebuddy/skills/humanpen` à la racine du projet.
</details>

<details>
<summary><b>Cursor, Gemini CLI, OpenCode, Copilot, Goose, Amp, Kiro et 35+ autres</b></summary>

Il s'agit d'un simple [Agent Skill](https://agentskills.io) : un dossier contenant un fichier
`SKILL.md`. Tout client qui implémente ce standard charge le même
dossier — seul le répertoire scanné diffère, et chaque client documente le sien. Clonez
le dépôt dans ce répertoire et le skill est installé.

```bash
git clone https://github.com/humanpen/humanpen-skill
```
</details>

Vous préférez un serveur MCP ? [humanpen-mcp](https://github.com/humanpen/humanpen-mcp)
propose exactement les mêmes opérations sous forme d'outils et fonctionne aussi dans Cursor, Windsurf, Cline,
OpenCode et Claude Desktop.

## Commandes

```bash
# Réduire les signaux de détection IA. --strategy : balanced | aggressive
python3 scripts/humanpen.py humanize paper.docx --strategy balanced

# Réécrire uniquement les passages signalés par un rapport de détection
python3 scripts/humanpen.py humanize paper.docx --report turnitin.pdf

# Ou uniquement les passages choisis : une liste JSON de leurs textes exacts
python3 scripts/humanpen.py humanize paper.docx --segments-file passages.json

# Contraindre la longueur (EXPÉRIMENTAL - limiter le nombre de mots réduit l'efficacité de la baisse du taux d'IA).
# Document entier (--min-words/--max-words), ou bornes par passage sur les passages
# signalés d'un rapport (`report` affiche le texte et les mots de chaque segment -> budgets.json) :
python3 scripts/humanpen.py humanize paper.docx --min-words 1500 --max-words 1800
python3 scripts/humanpen.py humanize paper.docx --report turnitin.pdf --segments-file budgets.json

# Poursuivre GRATUITEMENT une tâche terminée (une fois par tâche) : relancer ses passages
# encore signalés avec un nouveau rapport généré pour ce résultat
python3 scripts/humanpen.py free-rehumanize <job_id> --report new-turnitin.pdf

# Unifier les citations et la bibliographie selon un seul style
python3 scripts/humanpen.py fix-citations paper.docx --style apa7

# Raccourcir selon un budget de mots, ou uniquement les passages choisis, chacun selon son propre budget
# ([{"text": ..., "max_words": N}]). --mode delete supprime des phrases entières à faible
# valeur informative et conserve tout le reste mot pour mot (par défaut : rewrite)
python3 scripts/humanpen.py condense paper.docx --max-words 4000
python3 scripts/humanpen.py condense paper.docx --segments-file budgets.json --mode delete

# Traduire en conservant la mise en page
python3 scripts/humanpen.py translate paper.docx --to zh

# Lire un rapport Turnitin/iThenticate : % d'IA global et passages signalés
python3 scripts/humanpen.py report turnitin.pdf

# Reprendre une tâche en cours et consulter le solde
python3 scripts/humanpen.py status <job_id> --download paper.docx
python3 scripts/humanpen.py balance

# Lister vos tâches ; annuler une tâche en attente ou en cours (crédits restitués) ;
# relancer une tâche échouée ou annulée (consomme des crédits)
python3 scripts/humanpen.py jobs --type humanize
python3 scripts/humanpen.py cancel <job_id>
python3 scripts/humanpen.py retry <job_id> --download paper.docx
```

Une tâche terminée affiche un JSON contenant `output` (emplacement du fichier généré) et
`credits_charged` (coût effectif). `--help` sur n'importe quelle commande liste ses options.

Styles de citation : APA 7, MLA 9, Harvard, Chicago (les deux variantes), IEEE, Vancouver,
GB/T 7714, AMA, ACS, OSCOLA. La traduction couvre 12 langues.

## Projets de recherche

En plus des documents, la même clé permet de confier une tâche complète de recherche, d'analyse de données ou de rédaction aux agents cloud de HumanPen
— les projets de la page **Start a project** : ils cadrent le besoin avec vous, proposent un plan, réalisent le
travail, le font relire et livrent les fichiers. Créez la clé en cochant **Research projects**.

```bash
# Démarrer : téléverser les fichiers d'entrée, envoyer la demande ; affiche project_id et after_seq
python3 scripts/humanpen.py project start "What drives churn? A 1,500-word report with the code." --file sales.csv

# Attendre que le projet requière votre intervention (questions, plan à confirmer) ou soit terminé
python3 scripts/humanpen.py project wait <project_id> --after <after_seq>

# Répondre, confirmer le plan affiché ou effectuer une autre action autorisée
python3 scripts/humanpen.py project act <project_id> confirm_plan --spec-version 1

# Télécharger la livraison en zip ; demander des modifications par message (nouvelle itération)
python3 scripts/humanpen.py project download <project_id> -o out/
python3 scripts/humanpen.py project message <project_id> "Add a section on pricing."

# Donner un nom avec --title au démarrage, ou renommer à tout moment
python3 scripts/humanpen.py project rename <project_id> "Churn drivers, Q3"

# Retrouver vos projets, du plus récent au plus ancien ; en supprimer un avec ses fichiers et livrables (irréversible)
python3 scripts/humanpen.py project list
python3 scripts/humanpen.py project delete <project_id>
```

La confirmation d'un plan lance le travail facturé selon l'utilisation réelle ; il n'y a pas de forfait fixe à l'avance. Pour l'exécuter sans supervision, démarrez-le avec un plafond que vous
acceptez de dépenser : `--max-credits 20000 --auto-confirm --answer-recommended` confirme les plans compatibles et choisit
les réponses recommandées, sans jamais dépasser ce plafond pour l'ensemble du projet.

## Deux points importants à savoir

**Les tâches prennent quelques minutes.** La commande attend et affiche la progression sur stderr.
L'interrompre n'annule pas la tâche — `status <job_id>` permet d'en reprendre le suivi.

**`ai_percent` peut valoir `null`, et c'est généralement une bonne nouvelle.** Turnitin affiche
`*` au lieu d'un chiffre dès que la détection IA passe **sous les 20 %** — il refuse de
chiffrer cette tranche, car la proportion de faux positifs y est trop élevée. `null` signifie donc
« moins de 20 %, et Turnitin n'en dira pas plus », jamais « 0 % » ni « aucun résultat ».

## Questions fréquentes

**Cela fera-t-il vraiment baisser un score IA Turnitin ?**
Généralement sous les 20 % dès le premier passage avec `balanced` — le seuil en dessous duquel
Turnitin affiche `*` à la place d'un pourcentage. S'il en reste au-dessus, repassez le résultat avec
le nouveau rapport ; seuls les passages encore signalés seront réécrits.

**Est-ce aussi compatible avec iThenticate ?**
Oui — fournissez indifféremment l'un ou l'autre rapport. Le format est détecté automatiquement depuis le fichier.

**Mon document est-il envoyé au modèle de chat ?**
Non. Le script téléverse le fichier et n'affiche qu'un chemin local. Un article de 40 pages ne consomme aucun token.

## Liens

- [Documentation API](https://api.humanpen.net/v1/docs.md) ·
  [Schéma OpenAPI](https://api.humanpen.net/v1/openapi.json)
- [humanpen-mcp](https://github.com/humanpen/humanpen-mcp) — les mêmes
  opérations sous forme de serveur MCP
- [humanpen.net](https://humanpen.net)

Apache-2.0
