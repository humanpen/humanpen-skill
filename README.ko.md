# humanpen-skill

[![License](https://img.shields.io/badge/license-Apache--2.0-blue.svg)](https://github.com/humanpen/humanpen-skill/blob/master/LICENSE)
[![Agent Skill](https://img.shields.io/badge/Agent_Skills-open_standard-6E56CF.svg)](https://agentskills.io)
[![Python](https://img.shields.io/badge/python-%3E%3D3.8-3776AB.svg)](https://python.org)

[English](https://github.com/humanpen/humanpen-skill/blob/master/README.md) · [简体中文](https://github.com/humanpen/humanpen-skill/blob/master/README.zh-CN.md) · [日本語](https://github.com/humanpen/humanpen-skill/blob/master/README.ja.md) · 한국어 · [Español](https://github.com/humanpen/humanpen-skill/blob/master/README.es.md) · [Français](https://github.com/humanpen/humanpen-skill/blob/master/README.fr.md) · [Deutsch](https://github.com/humanpen/humanpen-skill/blob/master/README.de.md) · [Português](https://github.com/humanpen/humanpen-skill/blob/master/README.pt.md) · [Italiano](https://github.com/humanpen/humanpen-skill/blob/master/README.it.md) · [العربية](https://github.com/humanpen/humanpen-skill/blob/master/README.ar.md)

[웹사이트](https://humanpen.net) · [요금제](https://humanpen.net/pricing) · [개발자 문서](https://humanpen.net/developers)

> **키워드:** AI humanizer, Agent Skill, Turnitin AI 검사, AI 탐지율 감소, AI 텍스트 휴머나이즈, AI 탐지 우회, docx AI 휴머나이저, AI 글쓰기 재작성, AI 작문 도구, Claude Code skill, Codex skill, iThenticate AI 리포트

**지정된 부분만 휴머나이즈하고, 나머지는 그대로 유지합니다.** [HumanPen](https://humanpen.net)을 위한 [Agent Skill](https://agentskills.io)입니다. 문서 전체를 휴머나이즈하거나, 사용자가 선택한 단락만 다시 작성하거나, Turnitin / iThenticate AI 탐지 리포트에서 표시된 문장만 자동으로 겨냥해 `.docx` / `.pptx` 파일을 직접 편집하며 서식, 표, 이미지, 인용, 수식은 온전히 보존합니다. 또한 12가지 스타일 간의 인용 변환, 목표 단어 수에 맞춘 요약(축약), 12개 언어 간 번역도 지원합니다.

## 주요 기능

- **탐지 리포트 기반 선택적 재작성** — Turnitin / iThenticate AI Writing Report를 불러와 표시된 단락만 정확히 찾아 다시 작성하며, 표시되지 않은 내용은 전혀 건드리지 않습니다
- **입력 서식 그대로 출력** — DOCX는 DOCX로, PPTX는 PPTX로 반환되며 서식, 표, 이미지, 수식이 손상 없이 유지되고 결과 파일도 그대로 편집할 수 있습니다
- **학술 구조 보존** — 본문 내 인용, 참고문헌 목록, 각주, 목차(TOC) 필드, 상호 참조, 그림 번호, 수식 및 특수 서식을 보호 대상으로 취급해 그대로 유지합니다
- **오류 주입 없음** — 의미와 문장 구조를 재구성해 표현을 바꿀 뿐, AI 탐지를 피하기 위해 일부러 문법 오류나 오탈자, 부자연스러운 문장을 삽입하지 않습니다
- **장문 문서 전체 처리** — 입력 단어 수 제한이 없으며 단일 파일 최대 100 MB까지 지원하므로 텍스트 상자에 쪼개 넣을 필요가 없습니다
- **남은 부분 무료 재실행** — 아직 탐지율이 남아 있다면 최신 리포트로 무료 재휴머나이즈를 실행해 AI 비율이 `*` 또는 0%로 떨어질 때까지 이어서 다듬을 수 있습니다
- **단어 수 제어(실험적 기능)** — 최소/최대 단어 수 범위를 지정해 출력 길이를 목표 범위 안에 맞출 수 있습니다
- **실제 수정량 기반 과금** — 문서 전체가 아니라 실제로 수정된 단어 수에만 과금되며, 실패하거나 취소된 작업은 비용이 청구되지 않고 크레딧은 만료되지 않습니다
- **별도 설치 불필요** — Python 3.8+ 표준 라이브러리만 사용하는 단일 Python 스크립트로 동작합니다

## API 키 발급

<https://humanpen.net>에서 회원가입한 뒤 <https://humanpen.net/settings/api-keys>에서
키를 생성하세요. 신규 계정에는 문서를 한 번 돌려 결과를 확인해 볼 수 있을 만큼의
무료 크레딧이 제공됩니다.

```bash
export HUMANPEN_API_KEY=hp_your_key
```

또는 이 디렉터리의 `.env.example`을 `.env`로 복사해 사용하세요(`.gitignore`에 등록되어 있습니다).

## 설치 방법

<details open>
<summary><b>Claude Code</b> (플러그인)</summary>

```
/plugin marketplace add humanpen/humanpen-skill
/plugin install humanpen@humanpen
```
</details>

<details>
<summary><b>Claude Code</b> (수동 설치)</summary>

```bash
git clone https://github.com/humanpen/humanpen-skill ~/.claude/skills/humanpen
```

특정 프로젝트 범위로만 설치하려면 저장소 내 `.claude/skills/humanpen`에 클론하세요.
</details>

<details>
<summary><b>OpenAI Codex</b></summary>

```bash
git clone https://github.com/humanpen/humanpen-skill ~/.agents/skills/humanpen
```

한 프로젝트에만 적용하고 싶다면 저장소 안의 `.agents/skills/` 경로도 Codex가
자동으로 읽습니다.
</details>

<details>
<summary><b>CodeBuddy / WorkBuddy</b></summary>

```bash
git clone https://github.com/humanpen/humanpen-skill ~/.codebuddy/skills/humanpen
```

프로젝트 범위 설치: 프로젝트 루트의 `.codebuddy/skills/humanpen`에 클론하세요.
</details>

<details>
<summary><b>Cursor, Gemini CLI, OpenCode, Copilot, Goose, Amp, Kiro 외 35개 이상 지원</b></summary>

표준 [Agent Skill](https://agentskills.io) 규격을 따르므로 `SKILL.md`가 들어 있는
폴더 하나로 동작합니다. 이 표준을 구현한 모든 클라이언트는 동일한 폴더를 읽어
들이며, 스캔하는 디렉터리 경로만 클라이언트마다 다릅니다(각 클라이언트 문서를
참고하세요). 해당 디렉터리에 저장소를 클론하면 바로 설치됩니다.

```bash
git clone https://github.com/humanpen/humanpen-skill
```
</details>

MCP 서버를 선호하시나요? [humanpen-mcp](https://github.com/humanpen/humanpen-mcp)는
동일한 기능을 MCP 도구로 제공하며 Cursor, Windsurf, Cline, OpenCode 및 Claude
Desktop에서도 동작합니다.

## 명령어

```bash
# AI 탐지 신호 낮추기. --strategy: balanced | aggressive
python3 scripts/humanpen.py humanize paper.docx --strategy balanced

# 탐지 리포트에 표시된 단락만 다시 작성하기
python3 scripts/humanpen.py humanize paper.docx --report turnitin.pdf

# 또는 직접 고른 단락만 작성하기: 정확한 텍스트들의 JSON 목록
python3 scripts/humanpen.py humanize paper.docx --segments-file passages.json

# 길이 제한 (실험적 기능 - 단어 수를 제한하면 AI 탐지율 감소 효과가 약해집니다).
# 문서 전체(--min-words/--max-words), 또는 리포트에서 표시된 단락별 범위 지정
# (`report`가 각 세그먼트의 텍스트와 단어 수를 출력 -> budgets.json):
python3 scripts/humanpen.py humanize paper.docx --min-words 1500 --max-words 1800
python3 scripts/humanpen.py humanize paper.docx --report turnitin.pdf --segments-file budgets.json

# 완료된 작업을 무료로 이어서 실행 (작업당 1회): 해당 작업 결과의 새 리포트로
# 여전히 표시된 단락만 다시 실행
python3 scripts/humanpen.py free-rehumanize <job_id> --report new-turnitin.pdf

# 본문 인용과 참고문헌 목록을 하나의 스타일로 통일
python3 scripts/humanpen.py fix-citations paper.docx --style apa7

# 목표 단어 수로 줄이거나 선택한 단락만 각자의 예산에 맞춰 축약
# ([{"text": ..., "max_words": N}]). --mode delete는 중요도가 낮은 문장 전체를
# 삭제하고 나머지 단어는 원문 그대로 유지합니다 (기본값: rewrite)
python3 scripts/humanpen.py condense paper.docx --max-words 4000
python3 scripts/humanpen.py condense paper.docx --segments-file budgets.json --mode delete

# 레이아웃을 유지한 채 번역
python3 scripts/humanpen.py translate paper.docx --to zh

# Turnitin/iThenticate 리포트 읽기: 전체 AI %, 표시된 단락 확인
python3 scripts/humanpen.py report turnitin.pdf

# 실행 중인 작업 상태 확인 및 크레딧 잔액 조회
python3 scripts/humanpen.py status <job_id> --download paper.docx
python3 scripts/humanpen.py balance

# 작업 목록 조회; 대기 중이거나 실행 중인 작업 취소(크레딧 반환);
# 실패하거나 취소된 작업 재실행(크레딧 소모)
python3 scripts/humanpen.py jobs --type humanize
python3 scripts/humanpen.py cancel <job_id>
python3 scripts/humanpen.py retry <job_id> --download paper.docx
```

작업이 완료되면 `output`(파일 저장 경로)과 `credits_charged`(차감된 크레딧)가
포함된 JSON이 출력됩니다. 모든 명령어에 `--help`를 붙이면 사용 가능한 플래그
목록을 볼 수 있습니다.

지원 인용 스타일: APA 7, MLA 9, Harvard, Chicago(모두 지원), IEEE, Vancouver,
GB/T 7714, AMA, ACS, OSCOLA. 번역은 12개 언어를 지원합니다.

## 연구 프로젝트

문서 작업 외에도 동일한 API 키로 연구, 데이터 분석, 글쓰기 작업 전체를 HumanPen 클라우드 에이전트에게 맡길 수 있습니다(**Start a project** 페이지의 프로젝트 기능과 동일). 에이전트가 요청 사항을 함께 구체화하고, 계획을 제안하며, 실제 작업을 수행하고 품질 검토를 거쳐 결과 파일을 전달합니다. 사용하려면 **Research projects** 항목을 체크해 API 키를 생성하세요.

```bash
# 시작: 입력 파일을 업로드하고 요청 전송; project_id와 after_seq 출력
python3 scripts/humanpen.py project start "What drives churn? A 1,500-word report with the code." --file sales.csv

# 사용자 입력(질문 답변, 계획 확정 등)이 필요하거나 완료될 때까지 대기
python3 scripts/humanpen.py project wait <project_id> --after <after_seq>

# 질문에 답하거나, 제시된 계획을 확정하거나, 허용된 다른 작업 수행
python3 scripts/humanpen.py project act <project_id> confirm_plan --spec-version 1

# 결과물을 zip으로 다운로드; 메시지로 수정 요청(새 라운드 시작)
python3 scripts/humanpen.py project download <project_id> -o out/
python3 scripts/humanpen.py project message <project_id> "Add a section on pricing."

# 시작 시 --title로 이름을 지정하거나 언제든 이름 변경
python3 scripts/humanpen.py project rename <project_id> "Churn drivers, Q3"

# 프로젝트를 최신순으로 조회; 파일 및 결과물과 함께 삭제(되돌릴 수 없음)
python3 scripts/humanpen.py project list
python3 scripts/humanpen.py project delete <project_id>
```

계획을 확정하면 유료 작업이 시작되며 사전 고정 가격 없이 실제 사용량만큼 과금됩니다. 무인으로 자동 실행하려면 지출 가능한 상한선을 함께 지정해 시작하세요. `--max-credits 20000 --auto-confirm --answer-recommended` 옵션을 주면 프로젝트 전체에서 해당 상한선을 넘지 않는 범위 내에서 적합한 계획을 자동 확정하고 권장 답변을 선택해 진행합니다.

## 알아두면 좋은 두 가지

**작업은 몇 분 정도 걸립니다.** 명령어는 stderr로 진행 상황을 출력하며 대기합니다.
중간에 중단하더라도 서버의 작업이 취소되지는 않으며, `status <job_id>`로 다시
이어서 확인할 수 있습니다.

**`ai_percent`가 `null`일 수 있으며, 보통 좋은 신호입니다.** Turnitin은 AI 작성
비율이 **20% 미만**이면 숫자 대신 `*`을 표시합니다. 이 구간은 오탐 비율이 너무
높아 수치를 매기지 않기 때문입니다. 따라서 `null`은 "20% 미만이며 Turnitin이 더
이상 수치를 제시하지 않음"을 뜻하며, 절대 "0%"나 "결과 없음"이 아닙니다.

## 자주 묻는 질문

**Turnitin AI 점수를 낮출 수 있나요?**
보통 `balanced` 모드로 한 번만 돌려도 Turnitin이 숫자 대신 `*`을 표시하는
기준인 20% 미만으로 내려갑니다. 기준에 미치지 못하면 결과 문서와 새 리포트를
다시 실행하세요. 여전히 표시된 단락만 골라 다시 작성됩니다.

**iThenticate 리포트도 지원하나요?**
네, 어느 쪽 리포트를 전달해도 됩니다. 파일에서 형식을 자동으로 판별합니다.

**내 문서 내용이 모델에 전송되나요?**
아니요. 파일을 업로드하고 경로를 출력합니다. 40페이지짜리 논문이라도 토큰을 전혀 소모하지 않습니다.

## 링크

- [API 문서](https://api.humanpen.net/v1/docs.md) ·
  [OpenAPI 스키마](https://api.humanpen.net/v1/openapi.json)
- [humanpen-mcp](https://github.com/humanpen/humanpen-mcp) — 동일한 기능을 제공하는 MCP 서버
- [humanpen.net](https://humanpen.net)

Apache-2.0
