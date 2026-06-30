# Пример хука: валидатор Bash + напоминание о gaps-отчёте

> Два примера хуков, готовых к адаптации.
> Скопировать в `.claude/hooks/`, сделать исполняемым (`chmod +x`), прописать в `settings.json`.

---

## Хук 1 — PreToolUse: валидатор опасных Bash-команд

**Событие:** `PreToolUse` на инструмент `Bash`
**Цель:** заблокировать потенциально деструктивные команды до их выполнения.

### Файл `.claude/hooks/validate-bash.sh`

```bash
#!/usr/bin/env bash
# Валидатор Bash-команд для PreToolUse
# Блокирует деструктивные паттерны; пропускает безопасные.

set -euo pipefail

# Читаем команду из stdin (Claude передаёт JSON-контекст)
INPUT=$(cat)
COMMAND=$(echo "$INPUT" | python3 -c "import sys,json; d=json.load(sys.stdin); print(d.get('tool_input',{}).get('command',''))" 2>/dev/null || true)

# Паттерны для блокировки
DANGEROUS_PATTERNS=(
  "rm -rf"
  "rm -r /"
  "DROP TABLE"
  "DROP DATABASE"
  "git push --force"
  "git reset --hard"
  "> /dev/sda"
)

for pattern in "${DANGEROUS_PATTERNS[@]}"; do
  if echo "$COMMAND" | grep -qF "$pattern"; then
    echo "BLOCK: обнаружена потенциально деструктивная команда: '$pattern'" >&2
    echo "Команда: $COMMAND" >&2
    echo "Чтобы выполнить намеренно — подтвердите явно в чате." >&2
    exit 2  # exit 2 = Claude показывает ошибку и запрашивает подтверждение
  fi
done

# Пропускаем безопасно
exit 0
```

### Запись в settings.json

```json
{
  "hooks": {
    "PreToolUse": [
      {
        "matcher": "Bash",
        "hooks": [
          {
            "type": "command",
            "command": "\"$CLAUDE_PROJECT_DIR/.claude/hooks/validate-bash.sh\"",
            "timeout": 10
          }
        ]
      }
    ]
  }
}
```

**Как работает:**
- `exit 0` — команда разрешена, Claude выполняет.
- `exit 2` — Claude показывает текст из stderr пользователю и запрашивает явное подтверждение.
- `exit 1` — ошибка хука (не блокирует команду, но логирует).

---

## Хук 2 — Stop: напоминание о gaps-отчёте

**Событие:** `Stop` (завершение сессии)
**Цель:** напомнить пользователю о незакрытых `NEEDS_RETRY` в reports/, если они есть.

### Файл `.claude/hooks/check-gaps-on-stop.sh`

```bash
#!/usr/bin/env bash
# Проверяет reports/ на незакрытые NEEDS_RETRY при завершении сессии.

set -euo pipefail

REPORTS_DIR="${CLAUDE_PROJECT_DIR:-$(pwd)}/reports"

if [ ! -d "$REPORTS_DIR" ]; then
  exit 0  # нет папки reports — всё ок
fi

NEEDS_RETRY=$(grep -rl "STATUS: NEEDS_RETRY" "$REPORTS_DIR" 2>/dev/null || true)
FAILED=$(grep -rl "STATUS: FAILED" "$REPORTS_DIR" 2>/dev/null || true)

if [ -n "$NEEDS_RETRY" ] || [ -n "$FAILED" ]; then
  echo "" >&2
  echo "========================================" >&2
  echo "ВНИМАНИЕ: незакрытые gaps в reports/" >&2
  echo "========================================" >&2

  if [ -n "$NEEDS_RETRY" ]; then
    echo "" >&2
    echo "NEEDS_RETRY (требуют повторного запуска стадии):" >&2
    echo "$NEEDS_RETRY" | while read -r f; do
      echo "  • $(basename "$f")" >&2
    done
  fi

  if [ -n "$FAILED" ]; then
    echo "" >&2
    echo "FAILED (требуют ручного вмешательства):" >&2
    echo "$FAILED" | while read -r f; do
      echo "  • $(basename "$f")" >&2
    done
  fi

  echo "" >&2
  echo "Проверьте reports/ перед следующим запуском." >&2

  # На macOS — звуковое оповещение
  if command -v afplay &>/dev/null; then
    afplay /System/Library/Sounds/Basso.aiff 2>/dev/null || true
  fi
fi

exit 0  # Stop-хук не блокирует завершение
```

### Запись в settings.json

```json
{
  "hooks": {
    "Stop": [
      {
        "hooks": [
          {
            "type": "command",
            "command": "\"$CLAUDE_PROJECT_DIR/.claude/hooks/check-gaps-on-stop.sh\"",
            "timeout": 15
          }
        ]
      }
    ]
  }
}
```

**Как работает:**
- При каждом завершении сессии (`Stop`) скрипт ищет в `reports/` файлы с `STATUS: NEEDS_RETRY` или `STATUS: FAILED`.
- Если находит — выводит список в stderr (Claude Code показывает это пользователю).
- На macOS дополнительно проигрывает звуковой сигнал.
- Всегда завершается с `exit 0` — не блокирует завершение сессии.

---

## Чеклист установки хука

```
1. Скопировать скрипт в .claude/hooks/<имя>.sh
2. chmod +x .claude/hooks/<имя>.sh
3. Добавить запись в settings.json (см. примеры выше)
4. Перезапустить сессию Claude Code
5. Проверить: settings.json без синтаксических ошибок (лишних запятых)?
6. Проверить: путь в command использует $CLAUDE_PROJECT_DIR (абсолютный)?
7. Проверить: указан timeout?
```

---

## Комбинирование хуков в settings.json

```json
{
  "hooks": {
    "PreToolUse": [
      {
        "matcher": "Bash",
        "hooks": [
          {
            "type": "command",
            "command": "\"$CLAUDE_PROJECT_DIR/.claude/hooks/validate-bash.sh\"",
            "timeout": 10
          }
        ]
      }
    ],
    "Stop": [
      {
        "hooks": [
          {
            "type": "command",
            "command": "\"$CLAUDE_PROJECT_DIR/.claude/hooks/check-gaps-on-stop.sh\"",
            "timeout": 15
          }
        ]
      }
    ],
    "Notification": [
      {
        "hooks": [
          {
            "type": "command",
            "command": "afplay /System/Library/Sounds/Glass.aiff",
            "timeout": 5
          }
        ]
      }
    ]
  }
}
```

> Более сложные примеры — в эталонном репо: https://github.com/disler/claude-code-hooks-mastery
