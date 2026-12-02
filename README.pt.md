# humanpen-skill

[![License](https://img.shields.io/badge/license-Apache--2.0-blue.svg)](https://github.com/humanpen/humanpen-skill/blob/master/LICENSE)
[![Agent Skill](https://img.shields.io/badge/Agent_Skills-open_standard-6E56CF.svg)](https://agentskills.io)
[![Python](https://img.shields.io/badge/python-%3E%3D3.8-3776AB.svg)](https://python.org)

[English](https://github.com/humanpen/humanpen-skill/blob/master/README.md) · [简体中文](https://github.com/humanpen/humanpen-skill/blob/master/README.zh-CN.md) · [日本語](https://github.com/humanpen/humanpen-skill/blob/master/README.ja.md) · [한국어](https://github.com/humanpen/humanpen-skill/blob/master/README.ko.md) · [Español](https://github.com/humanpen/humanpen-skill/blob/master/README.es.md) · [Français](https://github.com/humanpen/humanpen-skill/blob/master/README.fr.md) · [Deutsch](https://github.com/humanpen/humanpen-skill/blob/master/README.de.md) · Português · [Italiano](https://github.com/humanpen/humanpen-skill/blob/master/README.it.md) · [العربية](https://github.com/humanpen/humanpen-skill/blob/master/README.ar.md)

[Site](https://humanpen.net) · [Preços](https://humanpen.net/pricing) · [Documentação para desenvolvedores](https://humanpen.net/developers)

> **Palavras-chave:** ai humanizer, humanizador de IA, agent skill, detecção de IA Turnitin, turnitin ai detection, reduzir índice de IA, humanizar texto de IA, contornar detecção de IA, humanizador de DOCX, reescritor de conteúdo IA, ferramenta de escrita com IA, claude code skill, codex skill, relatório de IA iThenticate

**Humanize o que foi sinalizado. Preserve o restante.** Uma [Agent Skill](https://agentskills.io) para o [HumanPen](https://humanpen.net) — um humanizador de IA em nível de documento capaz de humanizar um documento inteiro, reescrever trechos selecionados pelo usuário ou focar automaticamente nos trechos sinalizados em um relatório de detecção de IA do Turnitin / iThenticate, editando arquivos `.docx` / `.pptx` no próprio arquivo original enquanto preserva formatação, tabelas, imagens, citações e fórmulas. Também converte citações entre 12 estilos, condensa para um orçamento de palavras e traduz entre 12 idiomas.

## Recursos

- **Reescrita seletiva por relatório de detecção** — importe um relatório de escrita com IA do Turnitin / iThenticate para localizar com precisão os trechos sinalizados; o conteúdo não sinalizado permanece intocado
- **Mesmo formato na entrada e na saída** — um DOCX retorna como DOCX e um PPTX como PPTX; formatação, tabelas, imagens e fórmulas permanecem intactas e o resultado continua editável
- **Estrutura acadêmica preservada** — citações no texto, listas de referências, notas de rodapé, campos de sumário (TOC), referências cruzadas, numeração de figuras, equações e formatações especiais são tratados como objetos protegidos
- **Sem injeção de erros** — reestrutura sentido e sintaxe para variar a expressão; nunca introduz erros gramaticais, ortográficos ou frases artificiais como estratégia contra detectores
- **Documentos completos** — sem limite de palavras por envio; um único arquivo pode ter até 100 MB, sem precisar dividir em caixas de texto
- **Reprocessamento gratuito** — ainda há trechos sinalizados? Re-humanize gratuitamente com um novo relatório até a taxa de IA cair para `*` ou 0%
- **Controle de contagem de palavras (experimental)** — defina um intervalo mínimo/máximo de palavras para manter a saída dentro da extensão desejada
- **Pague por reescrita** — cobrança calculada apenas sobre as palavras efetivamente alteradas, não sobre o documento inteiro; tarefas que falham ou são canceladas não custam nada; créditos nunca expiram
- **Nada para instalar** — um único script Python, apenas biblioteca padrão, Python 3.8+

## Obtenha uma chave

Cadastre-se em <https://humanpen.net> e crie uma chave em
<https://humanpen.net/settings/api-keys>. Novas contas recebem créditos gratuitos
iniciais, suficientes para processar um documento e conferir o resultado.

```bash
export HUMANPEN_API_KEY=hp_your_key
```

Ou copie `.env.example` para `.env` neste diretório — ele já está no `.gitignore`.

## Instalação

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

Prefere no escopo do projeto? Clone em `.claude/skills/humanpen` dentro do repositório.
</details>

<details>
<summary><b>OpenAI Codex</b></summary>

```bash
git clone https://github.com/humanpen/humanpen-skill ~/.agents/skills/humanpen
```

O Codex também lê `.agents/skills/` dentro de um repositório, caso prefira limitar
a instalação a um único projeto.
</details>

<details>
<summary><b>CodeBuddy / WorkBuddy</b></summary>

```bash
git clone https://github.com/humanpen/humanpen-skill ~/.codebuddy/skills/humanpen
```

Escopo do projeto: clone em `.codebuddy/skills/humanpen` na raiz do projeto.
</details>

<details>
<summary><b>Cursor, Gemini CLI, OpenCode, Copilot, Goose, Amp, Kiro e mais de 35 outros</b></summary>

Esta é uma [Agent Skill](https://agentskills.io) padrão: uma pasta contendo um
`SKILL.md`. Todo cliente que implementa o padrão carrega a mesma pasta — muda apenas
o diretório que ele verifica, conforme a documentação de cada ferramenta. Clone o
repositório nesse diretório e a skill estará instalada.

```bash
git clone https://github.com/humanpen/humanpen-skill
```
</details>

Prefere um servidor MCP? O [humanpen-mcp](https://github.com/humanpen/humanpen-mcp)
oferece as mesmas operações como ferramentas e também funciona no Cursor, Windsurf, Cline,
OpenCode e Claude Desktop.

## Comandos

```bash
# Reduz os sinais de detecção de IA. --strategy: balanced | aggressive
python3 scripts/humanpen.py humanize paper.docx --strategy balanced

# Reescreve apenas os trechos sinalizados por um relatório de detecção
python3 scripts/humanpen.py humanize paper.docx --report turnitin.pdf

# Ou apenas os trechos que você escolher: uma lista JSON com os textos exatos
python3 scripts/humanpen.py humanize paper.docx --segments-file passages.json

# Restringe a extensão (EXPERIMENTAL - um limite de palavras reduz a eficácia na queda do índice de IA).
# Documento inteiro (--min-words/--max-words), ou limites por trecho nos trechos
# sinalizados de um relatório (`report` imprime text e words de cada segmento -> budgets.json):
python3 scripts/humanpen.py humanize paper.docx --min-words 1500 --max-words 1800
python3 scripts/humanpen.py humanize paper.docx --report turnitin.pdf --segments-file budgets.json

# Continua uma tarefa concluída GRATUITAMENTE (uma vez por tarefa): reprocessa os trechos
# ainda sinalizados usando um novo relatório gerado sobre o resultado dessa tarefa
python3 scripts/humanpen.py free-rehumanize <job_id> --report new-turnitin.pdf

# Converte citações e lista de referências para um único estilo
python3 scripts/humanpen.py fix-citations paper.docx --style apa7

# Reduz para um orçamento de palavras, ou apenas trechos escolhidos, cada um com seu próprio orçamento
# ([{"text": ..., "max_words": N}]). --mode delete remove frases inteiras de baixo valor
# mantendo todas as demais palavras literalmente intactas (padrão: rewrite)
python3 scripts/humanpen.py condense paper.docx --max-words 4000
python3 scripts/humanpen.py condense paper.docx --segments-file budgets.json --mode delete

# Traduz mantendo o layout
python3 scripts/humanpen.py translate paper.docx --to zh

# Lê um relatório do Turnitin/iThenticate: percentual geral de IA e trechos sinalizados
python3 scripts/humanpen.py report turnitin.pdf

# Acompanha uma tarefa em andamento e consulta o saldo
python3 scripts/humanpen.py status <job_id> --download paper.docx
python3 scripts/humanpen.py balance

# Lista suas tarefas; cancela uma tarefa na fila ou em execução (os créditos retornam);
# executa novamente uma tarefa que falhou ou foi cancelada (consome créditos)
python3 scripts/humanpen.py jobs --type humanize
python3 scripts/humanpen.py cancel <job_id>
python3 scripts/humanpen.py retry <job_id> --download paper.docx
```

Uma tarefa concluída imprime um JSON com `output` (onde o arquivo foi salvo) e
`credits_charged` (quanto custou). `--help` em qualquer comando lista suas opções.

Estilos de citação: APA 7, MLA 9, Harvard, Chicago (ambos), IEEE, Vancouver,
GB/T 7714, AMA, ACS, OSCOLA. A tradução cobre 12 idiomas.

## Projetos de pesquisa

Além de documentos, a mesma chave pode entregar toda uma tarefa de pesquisa, análise de dados ou escrita aos agentes em nuvem do HumanPen
— os projetos da página **Start a project**: eles definem o escopo da solicitação com você, propõem um plano, executam o
trabalho, fazem a revisão e entregam os arquivos. Crie a chave com **Research projects** marcado.

```bash
# Inicia: envia os arquivos de entrada e a solicitação; imprime project_id e after_seq
python3 scripts/humanpen.py project start "What drives churn? A 1,500-word report with the code." --file sales.csv

# Aguarda até que precise de você (perguntas, plano para confirmar) ou seja concluído
python3 scripts/humanpen.py project wait <project_id> --after <after_seq>

# Responde, confirma o plano exibido ou executa outra ação permitida
python3 scripts/humanpen.py project act <project_id> confirm_plan --spec-version 1

# Baixa a entrega como zip; solicita alterações com uma mensagem (uma nova rodada)
python3 scripts/humanpen.py project download <project_id> -o out/
python3 scripts/humanpen.py project message <project_id> "Add a section on pricing."

# Define o nome com --title ao iniciar ou renomeia a qualquer momento
python3 scripts/humanpen.py project rename <project_id> "Churn drivers, Q3"

# Lista seus projetos, do mais recente ao mais antigo; exclui um projeto com seus arquivos e entregas (irreversível)
python3 scripts/humanpen.py project list
python3 scripts/humanpen.py project delete <project_id>
```

Confirmar um plano inicia o trabalho pago, cobrado pelo consumo real; não há preço fechado antecipado. Para deixar rodando sem supervisão, inicie com um teto que você esteja
disposto a gastar: `--max-credits 20000 --auto-confirm --answer-recommended` confirma planos compatíveis e responde com
as alternativas recomendadas, sem nunca ultrapassar esse limite em todo o projeto.

## Duas coisas que vale saber

**As tarefas levam minutos.** O comando aguarda imprimindo o progresso em stderr.
Interrompê-lo não cancela a tarefa — `status <job_id>` retoma o acompanhamento.

**`ai_percent` pode ser `null`, e geralmente isso é uma boa notícia.** O Turnitin exibe
`*` em vez de um número sempre que o índice de escrita por IA fica **abaixo de 20%** — ele não
quantifica essa faixa porque há muitos falsos positivos. Portanto, `null` significa
"abaixo de 20%, e o Turnitin não informa mais do que isso", nunca "0%" e nunca "sem resultado".

## Perguntas frequentes

**Isso realmente reduz a pontuação de IA no Turnitin?**
Geralmente fica abaixo de 20% em uma única passada com `balanced` — o limite abaixo do qual
o Turnitin exibe `*` em vez de um número. Se ainda passar, processe o resultado novamente
com o novo relatório; apenas os trechos ainda sinalizados serão reescritos.

**Funciona também com o iThenticate?**
Sim — passe qualquer um dos dois relatórios. O formato é detectado automaticamente a partir do arquivo.

**Meu documento é enviado para o modelo?**
Não. Ele envia o arquivo e imprime um caminho local. Um artigo de 40 páginas não consome tokens.

## Links

- [Documentação da API](https://api.humanpen.net/v1/docs.md) ·
  [Esquema OpenAPI](https://api.humanpen.net/v1/openapi.json)
- [humanpen-mcp](https://github.com/humanpen/humanpen-mcp) — as mesmas
  operações como servidor MCP
- [humanpen.net](https://humanpen.net)

Apache-2.0
