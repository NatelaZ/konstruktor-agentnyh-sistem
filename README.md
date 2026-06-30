# Конструктор агентных систем · Agent System Builder

> Skill-оркестратор для Claude Code (и других агентных сред через `AGENTS.md`), который
> **ведёт сборку агентных и мультиагентных систем по фазам** и сам пользуется встроенной
> базой знаний и шаблонами.
>
> A skill-orchestrator for Claude Code (and other agent runtimes via `AGENTS.md`) that
> **drives the construction of agentic / multi-agent systems phase by phase**, using a
> built-in knowledge base and reusable templates.

---

## 🇷🇺 Что это

Не справочник, который читают, а **активный движок**. Когда вы говорите «построй агентную
систему / нужен агент под задачу X / собери pipeline из агентов / сделай скилл» — Конструктор
ведёт вас по фиксированному порядку фаз и **создаёт реальные файлы** системы.

**Фазы сборки:** `0 Замысел/ТЗ → 1 Архитектура → 2 Проектирование агента → 3 Контекст/память
→ 4 Оркестрация → 5 Интеграции → 6 Тест`.

**Что внутри:**
- **`SKILL.md`** — оркестратор: процесс по фазам, два режима (полная сборка / быстрая сверка),
  протокол обратной связи между агентами.
- **`references/`** — база знаний:
  - `01-principy.md` — 12 принципов (P1–P12) + свод антипаттернов;
  - `02-zhiznennyy-cikl.md` — 7 фаз с чек-листами;
  - `03-recepty.md` — 5 рецептов готовых систем (одиночный агент, **pipeline-эстафета с
    дозапросом недостающего**, оркестратор + 3–5 специалистов, агент с долгой памятью,
    skill-расширение);
  - `04-perenosimost.md` — переносимость между Claude Code, Codex и др.;
  - аппендиксы: справочник по концептам, каталог 28 эталонных репозиториев, маршрут практики.
- **`templates/`** — заготовки: агент (7 блоков), скилл, оркестратор, `CLAUDE.md`, `AGENTS.md`,
  ТЗ, scaffold мультиагентной системы, паспорт сборки, gaps-протокол, сниппеты routing,
  примеры хуков.

**Ключевые идеи:**
- **Переносимость:** системы строятся под Claude Code **и Codex** (и др.) — канонический
  `AGENTS.md` как ядро, тонкие платформенные адаптеры поверх.
- **Скрипты-first (P12):** всё, что можно сделать скриптом, делается скриптом — ради экономии
  контекста и точного повторения шагов.
- **Передача задач через файлы-отчёты** с протоколом обратной связи (агент при нехватке данных
  не молчит, а просит дооформить предыдущую стадию через оркестратора).

### Установка (Claude Code)
Скопируйте папку в каталог скиллов:
```bash
git clone https://github.com/NatelaZ/konstruktor-agentnyh-sistem.git \
  ~/.claude/skills/konstruktor-agentnyh-sistem
```
В новой сессии скилл подхватится по триггеру. Скажите, например: «построй агентную систему,
которая раз в неделю делает посты из моих материалов».

### Использование в Codex и других средах
База знаний и шаблоны платформо-нейтральны. Сгенерированные системы кладут правила в
`AGENTS.md` (открытый кросс-инструментальный стандарт), который Codex CLI, Cursor, Gemini CLI
читают нативно. Подробности — `references/04-perenosimost.md`.

---

## 🇬🇧 What it is

Not a document you read — an **active engine**. When you say "build an agent system / I need an
agent for task X / assemble a pipeline of agents / make a skill", the builder walks you through
a fixed sequence of phases and **creates the actual system files**.

**Build phases:** `0 Intent/Spec → 1 Architecture → 2 Agent design → 3 Context/memory
→ 4 Orchestration → 5 Integrations → 6 Test`.

**Highlights:**
- **Portability:** systems target Claude Code **and Codex** (and others) — a canonical
  `AGENTS.md` core with thin platform adapters.
- **Scripts-first (P12):** anything a script can do deterministically is done by a script —
  for context economy and exact repeatability.
- **File-based hand-off** between agents with a feedback protocol (a downstream agent that
  lacks data raises a gap request; the orchestrator re-runs the upstream stage).

### Install (Claude Code)
```bash
git clone https://github.com/NatelaZ/konstruktor-agentnyh-sistem.git \
  ~/.claude/skills/konstruktor-agentnyh-sistem
```
The skill auto-activates in a new session on matching prompts.

### Codex / other runtimes
The knowledge base and templates are platform-neutral. Generated systems put project rules in
`AGENTS.md` (an open cross-tool standard read natively by Codex CLI, Cursor, Gemini CLI). See
`references/04-perenosimost.md`.

---

## Структура / Layout
```
SKILL.md                      # оркестратор / orchestrator
references/                   # база знаний / knowledge base (principles, lifecycle, recipes, portability, appendices)
templates/                    # заготовки / reusable templates
```

## Атрибуция / Credits
Методология обобщена и переосмыслена на основе курса **Nick Wells** по AI-автоматизации
бизнес-процессов и публичных инженерных практик **Anthropic** (Claude Code, «Building Effective
Agents», «Writing effective tools for AI agents»). Это независимая переработка-методология, не
аффилированная с указанными источниками. Прямые материалы курса в репозиторий не включены.

The methodology is generalized and re-synthesized from **Nick Wells'** course on AI business
automation and public engineering practices by **Anthropic**. Independent reimplementation; not
affiliated. No course materials are included.

## Лицензия / License
[MIT](LICENSE).
