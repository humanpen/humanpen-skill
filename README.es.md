# humanpen-skill

[![License](https://img.shields.io/badge/license-Apache--2.0-blue.svg)](https://github.com/humanpen/humanpen-skill/blob/master/LICENSE)
[![Agent Skill](https://img.shields.io/badge/Agent_Skills-open_standard-6E56CF.svg)](https://agentskills.io)
[![Python](https://img.shields.io/badge/python-%3E%3D3.8-3776AB.svg)](https://python.org)

[English](https://github.com/humanpen/humanpen-skill/blob/master/README.md) · [简体中文](https://github.com/humanpen/humanpen-skill/blob/master/README.zh-CN.md) · [日本語](https://github.com/humanpen/humanpen-skill/blob/master/README.ja.md) · [한국어](https://github.com/humanpen/humanpen-skill/blob/master/README.ko.md) · Español · [Français](https://github.com/humanpen/humanpen-skill/blob/master/README.fr.md) · [Deutsch](https://github.com/humanpen/humanpen-skill/blob/master/README.de.md) · [Português](https://github.com/humanpen/humanpen-skill/blob/master/README.pt.md) · [Italiano](https://github.com/humanpen/humanpen-skill/blob/master/README.it.md) · [العربية](https://github.com/humanpen/humanpen-skill/blob/master/README.ar.md)

[Sitio web](https://humanpen.net) · [Precios](https://humanpen.net/pricing) · [Documentación para desarrolladores](https://humanpen.net/developers)

> **Palabras clave:** humanizador de IA, AI humanizer, agent skill, detección de IA de Turnitin, turnitin ai detection, reducir porcentaje de IA, humanizar texto de IA, detector de IA, humanizador de DOCX, reescritor de contenido con IA, herramienta de escritura con IA, claude code skill, codex skill, informe de IA de iThenticate

**Humaniza lo marcado. Conserva el resto.** Una [Agent Skill](https://agentskills.io) para [HumanPen](https://humanpen.net), un humanizador de IA a nivel de documento capaz de humanizar un documento completo, reescribir pasajes seleccionados por el usuario o actuar automáticamente sobre el texto marcado en un informe de detección de IA de Turnitin / iThenticate, editando archivos `.docx` / `.pptx` directamente sin perder el formato, las tablas, las imágenes, las citas ni las fórmulas. También convierte citas entre 12 estilos, condensa documentos a un límite de palabras y traduce entre 12 idiomas.

## Características

- **Reescritura selectiva según informe de detección** — importa un informe de escritura con IA de Turnitin / iThenticate para localizar exactamente los pasajes marcados; el contenido no marcado nunca se modifica
- **Mismo formato de entrada y salida** — un DOCX vuelve como DOCX y un PPTX como PPTX; el formato, las tablas, las imágenes y las fórmulas se mantienen intactos y el resultado sigue siendo editable
- **Estructura académica preservada** — las citas en el texto, listas de referencias, notas al pie, tablas de contenido (TOC), referencias cruzadas, numeración de figuras, ecuaciones y formatos especiales se tratan como objetos protegidos
- **Sin inyección de errores** — reestructura el significado y la sintaxis para variar la expresión; nunca introduce errores gramaticales, faltas de ortografía ni frases forzadas para evadir detectores
- **Documentos completos** — sin límite de palabras por entrada; un solo archivo puede pesar hasta 100 MB, sin necesidad de dividirlo en cuadros de texto
- **Reintentos gratuitos** — ¿sigue apareciendo marcado? Rehumaniza gratis con un informe actualizado hasta que la tasa de IA baje a `*` o 0 %
- **Control de extensión (experimental)** — define un rango mínimo/máximo de palabras para mantener el resultado dentro de una longitud objetivo
- **Pago por reescritura** — se factura solo por las palabras modificadas, no por todo el documento; las tareas fallidas o canceladas no tienen coste y los créditos no caducan
- **Sin instalación adicional** — un único script en Python, solo con la biblioteca estándar, Python 3.8+

## Obtén una clave

Regístrate en <https://humanpen.net> y crea una clave en
<https://humanpen.net/settings/api-keys>. Las cuentas nuevas comienzan con
créditos gratuitos, suficientes para procesar un documento y comprobar el resultado.

```bash
export HUMANPEN_API_KEY=hp_your_key
```

O copia `.env.example` a `.env` en este directorio — está excluido en gitignore.

## Instalación

<details open>
<summary><b>Claude Code</b> (plugin)</summary>

```
/plugin marketplace add humanpen/humanpen-skill
/plugin install humanpen@humanpen
```
</details>

<details>
<summary><b>Claude Code</b> (manual)</summary>

```bash
git clone https://github.com/humanpen/humanpen-skill ~/.claude/skills/humanpen
```

¿Prefieres instalarlo solo para un proyecto? Clónalo en `.claude/skills/humanpen` dentro del repositorio.
</details>

<details>
<summary><b>OpenAI Codex</b></summary>

```bash
git clone https://github.com/humanpen/humanpen-skill ~/.agents/skills/humanpen
```

Codex también lee `.agents/skills/` dentro de un repositorio si prefieres
limitarlo a un único proyecto.
</details>

<details>
<summary><b>CodeBuddy / WorkBuddy</b></summary>

```bash
git clone https://github.com/humanpen/humanpen-skill ~/.codebuddy/skills/humanpen
```

Para un solo proyecto: clónalo en `.codebuddy/skills/humanpen` en la raíz del proyecto.
</details>

<details>
<summary><b>Cursor, Gemini CLI, OpenCode, Copilot, Goose, Amp, Kiro y más de 35 clientes</b></summary>

Es una [Agent Skill](https://agentskills.io) estándar: una carpeta con un
archivo `SKILL.md` en su interior. Todo cliente compatible con el estándar carga
la misma carpeta —solo cambia el directorio que escanea, y cada herramienta
documenta el suyo. Clona el repositorio en ese directorio y la skill quedará
instalada.

```bash
git clone https://github.com/humanpen/humanpen-skill
```
</details>

¿Prefieres un servidor MCP? [humanpen-mcp](https://github.com/humanpen/humanpen-mcp)
ofrece las mismas operaciones como herramientas y también funciona en Cursor,
Windsurf, Cline, OpenCode y Claude Desktop.

## Comandos

```bash
# Reduce las señales de detección de IA. --strategy: balanced | aggressive
python3 scripts/humanpen.py humanize paper.docx --strategy balanced

# Reescribe solo los pasajes marcados en un informe de detección
python3 scripts/humanpen.py humanize paper.docx --report turnitin.pdf

# O solo los pasajes que elijas: una lista JSON con sus textos exactos
python3 scripts/humanpen.py humanize paper.docx --segments-file passages.json

# Limita la longitud (EXPERIMENTAL: restringir palabras debilita la reducción de IA).
# Para todo el documento (--min-words/--max-words) o límites por pasaje sobre los
# fragmentos marcados de un informe (`report` imprime text y words de cada segmento -> budgets.json):
python3 scripts/humanpen.py humanize paper.docx --min-words 1500 --max-words 1800
python3 scripts/humanpen.py humanize paper.docx --report turnitin.pdf --segments-file budgets.json

# Continúa GRATIS una tarea terminada (una vez por tarea): reprocesa los pasajes
# que sigan marcados usando un nuevo informe del resultado de esa tarea
python3 scripts/humanpen.py free-rehumanize <job_id> --report new-turnitin.pdf

# Unifica citas y lista de referencias en un solo estilo
python3 scripts/humanpen.py fix-citations paper.docx --style apa7

# Acorta a un presupuesto de palabras, o solo pasajes elegidos, cada uno con su límite
# ([{"text": ..., "max_words": N}]). --mode delete elimina oraciones completas de
# bajo valor y conserva el resto palabra por palabra (predeterminado: rewrite)
python3 scripts/humanpen.py condense paper.docx --max-words 4000
python3 scripts/humanpen.py condense paper.docx --segments-file budgets.json --mode delete

# Traduce manteniendo el diseño
python3 scripts/humanpen.py translate paper.docx --to zh

# Lee un informe de Turnitin/iThenticate: % global de IA y pasajes marcados
python3 scripts/humanpen.py report turnitin.pdf

# Consulta una tarea en curso y el saldo disponible
python3 scripts/humanpen.py status <job_id> --download paper.docx
python3 scripts/humanpen.py balance

# Lista tus tareas; cancela una en cola o en ejecución (devuelve los créditos);
# vuelve a ejecutar una tarea fallida o cancelada (consume créditos)
python3 scripts/humanpen.py jobs --type humanize
python3 scripts/humanpen.py cancel <job_id>
python3 scripts/humanpen.py retry <job_id> --download paper.docx
```

Al finalizar, una tarea imprime un JSON con `output` (donde se guardó el
archivo) y `credits_charged` (lo que costó). `--help` en cualquier comando
muestra sus opciones.

Estilos de cita: APA 7, MLA 9, Harvard, Chicago (ambas variantes), IEEE,
Vancouver, GB/T 7714, AMA, ACS, OSCOLA. La traducción cubre 12 idiomas.

## Proyectos de investigación

Además de documentos, la misma clave permite encargar una tarea completa de investigación, análisis de datos o redacción a los agentes en la nube de HumanPen
—los proyectos de la página **Start a project**: acotan la solicitud contigo, proponen un plan, realizan el
trabajo, lo someten a revisión y entregan archivos. Crea la clave con **Research projects** marcado.

```bash
# Inicia: sube los archivos de entrada y envía la solicitud; imprime project_id y after_seq
python3 scripts/humanpen.py project start "What drives churn? A 1,500-word report with the code." --file sales.csv

# Espera hasta que necesite tu intervención (preguntas, un plan por confirmar) o haya terminado
python3 scripts/humanpen.py project wait <project_id> --after <after_seq>

# Responde, confirma el plan mostrado o ejecuta otra acción permitida
python3 scripts/humanpen.py project act <project_id> confirm_plan --spec-version 1

# Descarga la entrega como archivo zip; solicita cambios con un mensaje (una nueva ronda)
python3 scripts/humanpen.py project download <project_id> -o out/
python3 scripts/humanpen.py project message <project_id> "Add a section on pricing."

# Ponle nombre con --title al iniciarlo o cámbialo en cualquier momento
python3 scripts/humanpen.py project rename <project_id> "Churn drivers, Q3"

# Lista tus proyectos, del más reciente al más antiguo; elimina uno con sus archivos y entregas (no se puede deshacer)
python3 scripts/humanpen.py project list
python3 scripts/humanpen.py project delete <project_id>
```

Confirmar un plan inicia el trabajo de pago, facturado según el uso real; no
hay un precio cerrado por adelantado. Para ejecutarlo de forma desatendida,
inícialo con un límite máximo que estés dispuesto a gastar:
`--max-credits 20000 --auto-confirm --answer-recommended` confirma los planes
que quepan en ese límite y responde con las opciones recomendadas, sin superar
nunca ese tope en todo el proyecto.

## Dos cosas que conviene saber

**Las tareas tardan minutos.** El comando espera mientras muestra el progreso por
stderr. Interrumpirlo no cancela la tarea: `status <job_id>` vuelve a conectarse
a ella.

**`ai_percent` puede ser `null`, y suele ser una buena noticia.** Turnitin
muestra `*` en lugar de un número siempre que la escritura con IA está **por
debajo del 20 %**: no cuantifica esa franja porque gran parte corresponde a
falsos positivos. Así que `null` significa «menos del 20 %, y Turnitin no
especifica más», nunca «0 %» ni «sin resultado».

## Preguntas frecuentes

**¿Reducirá esto la puntuación de IA en Turnitin?**
Por lo general queda por debajo del 20 % en una sola pasada con `balanced` —el
umbral por debajo del cual Turnitin muestra `*` en lugar de un número. Si no
baja lo suficiente, vuelve a procesar el resultado con el nuevo informe; solo se
reescriben los pasajes que sigan marcados.

**¿Funciona también con iThenticate?**
Sí — pasa cualquiera de los dos informes. El formato se detecta directamente del archivo.

**¿Se envía mi documento al modelo?**
No. Solo se sube el archivo y se imprime una ruta. Un artículo de 40 páginas no
consume tokens.

## Enlaces

- [Documentación de la API](https://api.humanpen.net/v1/docs.md) ·
  [Esquema OpenAPI](https://api.humanpen.net/v1/openapi.json)
- [humanpen-mcp](https://github.com/humanpen/humanpen-mcp) — las mismas
  operaciones como servidor MCP
- [humanpen.net](https://humanpen.net)

Apache-2.0
