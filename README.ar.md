# humanpen-skill

[![License](https://img.shields.io/badge/license-Apache--2.0-blue.svg)](https://github.com/humanpen/humanpen-skill/blob/master/LICENSE)
[![Agent Skill](https://img.shields.io/badge/Agent_Skills-open_standard-6E56CF.svg)](https://agentskills.io)
[![Python](https://img.shields.io/badge/python-%3E%3D3.8-3776AB.svg)](https://python.org)

[English](https://github.com/humanpen/humanpen-skill/blob/master/README.md) · [简体中文](https://github.com/humanpen/humanpen-skill/blob/master/README.zh-CN.md) · [日本語](https://github.com/humanpen/humanpen-skill/blob/master/README.ja.md) · [한국어](https://github.com/humanpen/humanpen-skill/blob/master/README.ko.md) · [Español](https://github.com/humanpen/humanpen-skill/blob/master/README.es.md) · [Français](https://github.com/humanpen/humanpen-skill/blob/master/README.fr.md) · [Deutsch](https://github.com/humanpen/humanpen-skill/blob/master/README.de.md) · [Português](https://github.com/humanpen/humanpen-skill/blob/master/README.pt.md) · [Italiano](https://github.com/humanpen/humanpen-skill/blob/master/README.it.md) · العربية

[الموقع الرسمي](https://humanpen.net) · [الأسعار](https://humanpen.net/pricing) · [وثائق المطورين](https://humanpen.net/developers)

> **الكلمات المفتاحية:** أنسنة نصوص الذكاء الاصطناعي، ai humanizer، مهارة وكيل agent skill، كشف الذكاء الاصطناعي Turnitin، خفض نسبة الذكاء الاصطناعي، humanize ai text، تجاوز كشف الذكاء الاصطناعي، أنسنة ملفات docx، إعادة صياغة المحتوى بالذكاء الاصطناعي، أداة كتابة أكاديمية، claude code skill، codex skill، تقرير iThenticate

**أنسِن ما تم رصده، وحافظ على الباقي كما هو.** مهارة [Agent Skill](https://agentskills.io) لمنصة [HumanPen](https://humanpen.net) — أداة لأنسنة النصوص على مستوى المستند الكامل، قادرة على أنسنة مستند بأكمله، أو إعادة صياغة فقرات يحددها المستخدم، أو استهداف المقاطع المرصودة تلقائياً من تقرير كشف الذكاء الاصطناعي في Turnitin / iThenticate، مع تعديل ملفات `.docx` / `.pptx` في مكانها مع الحفاظ على التنسيق والجداول والصور والاستشهادات والمعادلات. كما تحوّل الاستشهادات بين 12 نمطاً، وتختصر المستندات وفق ميزانية كلمات محددة، وتترجم بين 12 لغة.

## الميزات

- **إعادة صياغة انتقائية بناءً على تقرير الكشف** — استورد تقرير الكتابة بالذكاء الاصطناعي من Turnitin / iThenticate لتحديد المقاطع المرصودة بدقة؛ ولن يُمس المحتوى غير المرصود إطلاقاً
- **الصيغة نفسها دخولاً وخروجاً** — يعود ملف DOCX كملف DOCX، وملف PPTX كملف PPTX؛ مع بقاء التنسيق والجداول والصور والمعادلات سليمة والملف قابلاً للتعديل بالكامل
- **الحفاظ على البنية الأكاديمية** — تُعامل الاستشهادات المتنية، وقوائم المراجع، والحواشي السفلية، وحقول جدول المحتويات، والإحالات المرجعية، وترقيم الأشكال، والمعادلات، والتنسيقات الخاصة كعناصر محمية
- **دون حقن أخطاء لغوية** — يعيد بناء المعنى والتركيب النحوي لتغيير الأسلوب؛ ولا يضيف أبداً أخطاءً نحوية أو إملائية أو جملاً ركيكة كحيلة لتجاوز الكشف
- **مستندات كاملة الطول** — لا يوجد حد أقصى لعدد الكلمات في المدخل؛ يمكن رفع ملف واحد يصل حجمه إلى 100 ميغابايت دون تقسيمه إلى مربعات نصية
- **متابعة مجانية عند الحاجة** — هل لا تزال هناك مقاطع مرصودة؟ أعد الأنسنة مجاناً بتقرير جديد حتى تنخفض نسبة الذكاء الاصطناعي إلى `*` أو 0%
- **التحكم في عدد الكلمات (تجريبي)** — حدّد نطاقاً أدنى وأقصى لعدد الكلمات لإبقاء المخرجات ضمن الطول المستهدف
- **الدفع مقابل ما يُعاد صياغته فقط** — تُحتسب التكلفة على الكلمات التي تغيرت فعلياً لا على المستند بأكمله؛ المهام الفاشلة والملغاة لا تكلّف شيئاً؛ والأرصدة لا تنتهي صلاحيتها
- **لا يتطلب أي تثبيت** — سكربت Python واحد يعتمد على المكتبة القياسية فقط، بإصدار Python 3.8+

## الحصول على مفتاح API

أنشئ حساباً عبر <https://humanpen.net> ثم أنشئ مفتاحاً عبر
<https://humanpen.net/settings/api-keys>. تبدأ الحسابات الجديدة برصيد مجاني،
يكفي لتمرير مستند عبر الأداة ومعاينة النتيجة.

```bash
export HUMANPEN_API_KEY=hp_your_key
```

أو انسخ `.env.example` إلى `.env` في هذا المجلد — فهو مستبعد في `.gitignore`.

## التثبيت

<details open>
<summary><b>Claude Code</b> (إضافة)</summary>

```
/plugin marketplace add humanpen/humanpen-skill
/plugin install humanpen@humanpen
```
</details>

<details>
<summary><b>Claude Code</b> (تثبيت يدوي)</summary>

```bash
git clone https://github.com/humanpen/humanpen-skill ~/.claude/skills/humanpen
```

هل تفضل حصره في مشروع واحد؟ استنسخه داخل `.claude/skills/humanpen` في المستودع.
</details>

<details>
<summary><b>OpenAI Codex</b></summary>

```bash
git clone https://github.com/humanpen/humanpen-skill ~/.agents/skills/humanpen
```

يقرأ Codex أيضاً المسار `.agents/skills/` داخل المستودع إن أردت حصره في مشروع واحد.
</details>

<details>
<summary><b>CodeBuddy / WorkBuddy</b></summary>

```bash
git clone https://github.com/humanpen/humanpen-skill ~/.codebuddy/skills/humanpen
```

على مستوى المشروع: استنسخه داخل `.codebuddy/skills/humanpen` في جذر المشروع.
</details>

<details>
<summary><b>Cursor وGemini CLI وOpenCode وCopilot وGoose وAmp وKiro وأكثر من 35 عميلاً آخر</b></summary>

هذه مهارة [Agent Skill](https://agentskills.io) قياسية: مجلد يحتوي على ملف
`SKILL.md`. كل عميل يطبّق المعيار القياسي يحمّل المجلد نفسه — والاختلاف الوحيد هو
المجلد الذي يفحصه كل عميل وفق توثيقه. استنسخ المستودع داخل ذلك المجلد
وستكون المهارة مثبتة.

```bash
git clone https://github.com/humanpen/humanpen-skill
```
</details>

هل تفضل خادم MCP؟ يوفر [humanpen-mcp](https://github.com/humanpen/humanpen-mcp)
العمليات نفسها كأدوات، ويعمل كذلك في Cursor وWindsurf وCline
وOpenCode وClaude Desktop.

## الأوامر

```bash
# خفض إشارات كشف الذكاء الاصطناعي. --strategy: balanced | aggressive
python3 scripts/humanpen.py humanize paper.docx --strategy balanced

# إعادة صياغة المقاطع التي رصدها تقرير الكشف فقط
python3 scripts/humanpen.py humanize paper.docx --report turnitin.pdf

# أو فقرات تختارها أنت فقط: قائمة JSON بنصوصها الدقيقة
python3 scripts/humanpen.py humanize paper.docx --segments-file passages.json

# تقييد الطول (تجريبي — تحديد سقف للكلمات يُضعف خفض نسبة الذكاء الاصطناعي).
# للمستند بأكمله (--min-words/--max-words)، أو بحدود لكل فقرة من الفقرات المرصودة في التقرير
# (يطبع أمر `report` نص كل مقطع وعدد كلماته -> budgets.json):
python3 scripts/humanpen.py humanize paper.docx --min-words 1500 --max-words 1800
python3 scripts/humanpen.py humanize paper.docx --report turnitin.pdf --segments-file budgets.json

# استكمال مهمة منتهية مجاناً (مرة واحدة لكل مهمة): أعد تشغيل المقاطع التي ما زالت
# مرصودة باستخدام تقرير جديد لنتيجة تلك المهمة
python3 scripts/humanpen.py free-rehumanize <job_id> --report new-turnitin.pdf

# توحيد الاستشهادات وقائمة المراجع إلى نمط واحد
python3 scripts/humanpen.py fix-citations paper.docx --style apa7

# الاختصار إلى ميزانية كلمات، أو لفقرات محددة فقط ولكلٍ منها ميزانيته الخاصة
# ([{"text": ..., "max_words": N}]). يحذف --mode delete الجمل منخفضة القيمة بالكامل
# ويبقي كل كلمة أخرى حرفياً (الافتراضي: rewrite)
python3 scripts/humanpen.py condense paper.docx --max-words 4000
python3 scripts/humanpen.py condense paper.docx --segments-file budgets.json --mode delete

# الترجمة مع الحفاظ على التخطيط والتنسيق
python3 scripts/humanpen.py translate paper.docx --to zh

# قراءة تقرير Turnitin/iThenticate: النسبة الإجمالية للذكاء الاصطناعي والمقاطع المرصودة
python3 scripts/humanpen.py report turnitin.pdf

# متابعة مهمة ما زالت قيد التشغيل، ومعرفة الرصيد
python3 scripts/humanpen.py status <job_id> --download paper.docx
python3 scripts/humanpen.py balance

# عرض مهامك؛ إلغاء مهمة في الانتظار أو قيد التشغيل (يعود رصيدها)؛ إعادة تشغيل
# مهمة فاشلة أو ملغاة (يستهلك رصيداً)
python3 scripts/humanpen.py jobs --type humanize
python3 scripts/humanpen.py cancel <job_id>
python3 scripts/humanpen.py retry <job_id> --download paper.docx
```

تطبع المهمة المنتهية كائن JSON يحتوي على `output` (مسار حفظ الملف) و`credits_charged`
(التكلفة المحتسبة). يعرض تمرير `--help` مع أي أمر قائمة خياراته.

أنماط الاستشهاد المدعومة: APA 7، MLA 9، Harvard، Chicago (كلاهما)، IEEE، Vancouver،
GB/T 7714، AMA، ACS، OSCOLA. وتغطي الترجمة 12 لغة.

## المشاريع البحثية

إلى جانب معالجة المستندات، يتيح المفتاح نفسه إسناد مهمة بحث أو تحليل بيانات أو كتابة متكاملة إلى وكلاء HumanPen السحابيين
— وهي مشاريع صفحة **Start a project**: يناقشون معك نطاق الطلب، ويقترحون خطة، وينفذون
العمل، ويخضعونه للمراجعة، ثم يسلمون الملفات. أنشئ المفتاح مع تفعيل خيار **Research projects**.

```bash
# البدء: رفع المدخلات وإرسال الطلب؛ يطبع project_id وafter_seq
python3 scripts/humanpen.py project start "What drives churn? A 1,500-word report with the code." --file sales.csv

# الانتظار حتى يحتاج المشروع تدخلك (أسئلة، أو خطة للتأكيد) أو حتى يكتمل
python3 scripts/humanpen.py project wait <project_id> --after <after_seq>

# الإجابة، أو تأكيد الخطة المعروضة عليك، أو اتخاذ إجراء آخر مسموح به
python3 scripts/humanpen.py project act <project_id> confirm_plan --spec-version 1

# تنزيل المخرجات كملف zip؛ أو طلب تعديلات برسالة (جولة جديدة)
python3 scripts/humanpen.py project download <project_id> -o out/
python3 scripts/humanpen.py project message <project_id> "Add a section on pricing."

# تسميته عبر --title عند البدء، أو إعادة تسميته في أي وقت
python3 scripts/humanpen.py project rename <project_id> "Churn drivers, Q3"

# استعراض مشاريعك، الأحدث أولاً؛ أو حذف مشروع بملفاته ومخرجاته (لا يمكن التراجع عنه)
python3 scripts/humanpen.py project list
python3 scripts/humanpen.py project delete <project_id>
```

تأكيد الخطة يبدأ العمل المدفوع، وتُحتسب التكلفة حسب الاستخدام الفعلي؛ ولا يوجد سعر مسبق. لتشغيله دون تدخل يدوي، ابدأه مع تحديد سقف
ترضى بإنفاقه: الخيار `--max-credits 20000 --auto-confirm --answer-recommended` يؤكد الخطط المناسبة ويجيب
بالإجابات الموصى بها، دون تجاوز ذلك السقف للمشروع بأكمله.

## نقطتان تستحقان المعرفة

**تستغرق المهام دقائق.** ينتظر الأمر مع طباعة التقدم إلى stderr.
ولا يؤدي مقاطعته إلى إلغاء المهمة — بل يواصل الأمر `status <job_id>` متابعتها.

**يمكن أن تكون قيمة `ai_percent` مساوية لـ `null`، وغالباً ما يكون ذلك خبراً ساراً.** يطبع Turnitin
علامة `*` بدلاً من رقم عندما تكون نسبة الكتابة بالذكاء الاصطناعي **أقل من 20%** — إذ يمتنع عن
تحديد رقم في هذا النطاق لكثرة الإيجابيات الكاذبة فيه. لذا فإن `null` تعني
"أقل من 20%، ولن يفصح Turnitin عن أكثر من ذلك"، وليست أبداً "0%" ولا "لا توجد نتيجة".

## أسئلة شائعة

**هل سيخفض هذا درجة الذكاء الاصطناعي في Turnitin؟**
غالباً إلى أقل من 20% من الجولة الأولى باستخدام وضع `balanced` — وهو الحد الذي
يطبع دونه Turnitin علامة `*` بدلاً من رقم. وإن لم ينخفض كفاية، أعد تمرير النتيجة
مع التقرير الجديد؛ ولن يُعاد صياغة سوى المقاطع التي بقيت مرصودة.

**هل يعمل مع iThenticate أيضاً؟**
نعم — مرّر أياً من التقريرين، إذ يتم التعرف على الصيغة تلقائياً من الملف.

**هل يُرسل مستندي إلى النموذج اللغوي؟**
لا. يرفع السكربت الملف ويطبع المسار فقط. البحث المكوّن من 40 صفحة لا يستهلك أي tokens.

## الروابط

- [وثائق API](https://api.humanpen.net/v1/docs.md) ·
  [مخطط OpenAPI](https://api.humanpen.net/v1/openapi.json)
- [humanpen-mcp](https://github.com/humanpen/humanpen-mcp) — العمليات نفسها
  بصيغة خادم MCP
- [humanpen.net](https://humanpen.net)

Apache-2.0
