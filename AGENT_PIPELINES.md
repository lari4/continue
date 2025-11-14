# Agent Pipelines Documentation

Документация всех рабочих процессов (pipelines) и схем взаимодействия компонентов в приложении Continue.

---

## Pipeline 1: Chat Mode (Базовый Диалог с AI)

**Назначение:** Базовый режим общения с AI без автоматических действий. AI предлагает изменения кода через кодовые блоки, которые пользователь может применить вручную.

**Основные файлы:**
- `gui/src/redux/thunks/streamResponse.ts` - точка входа
- `gui/src/redux/thunks/streamNormalInput.ts` - конструирование сообщений
- `core/llm/streamChat.ts` - оркестрация LLM streaming
- `core/llm/defaultSystemMessages.ts` - системные промты

### Схема потока данных:

```
┌─────────────────┐
│ Пользователь    │
│ вводит вопрос   │
└────────┬────────┘
         │
         ▼
┌─────────────────────────────────────────┐
│ streamResponseThunk                      │
│ - Получает состояние редактора          │
│ - Разрешает context providers           │
└────────┬────────────────────────────────┘
         │
         ▼
┌─────────────────────────────────────────┐
│ streamNormalInput                        │
│ - Выбирает системное сообщение:         │
│   * DEFAULT_CHAT_SYSTEM_MESSAGE          │
│ - Компилирует историю + контекст         │
│ - Добавляет правила (rules)              │
└────────┬────────────────────────────────┘
         │
         ▼
┌─────────────────────────────────────────┐
│ llmStreamChat()                          │
│ - Проверяет legacy slash команды         │
│ - Вызывает model.streamChat()            │
└────────┬────────────────────────────────┘
         │
         ▼
┌─────────────────────────────────────────┐
│ LLM Provider (OpenAI/Anthropic/etc)      │
│ - Обрабатывает запрос                    │
│ - Возвращает stream chunks               │
└────────┬────────────────────────────────┘
         │
         ▼
┌─────────────────────────────────────────┐
│ Response Processing                      │
│ - Стримит текст по чанкам                │
│ - Отображает в GUI                       │
│ - Сохраняет в истории                    │
└─────────────────────────────────────────┘
```

### Пример потока данных:

**Вход:**
```typescript
{
  userInput: "Напиши функцию для сортировки массива",
  history: [...previousMessages],
  contextItems: [...@mentionedFiles],
  mode: "chat"
}
```

**Системное сообщение (конструируется):**
```
<important_rules>
  You are in chat mode.

  If the user asks to make changes to files offer that they can
  use the Apply Button on the code block, or switch to Agent Mode.

  Always include the language and file name in code blocks.

  Use lazy comments for code snippets:
  // ... existing code ...
  {{ modified code here }}
  // ... rest of code ...
</important_rules>
```

**Отправляется в LLM:**
```typescript
[
  { role: "system", content: systemMessage },
  ...history,
  { role: "user", content: "Напиши функцию для сортировки массива" }
]
```

**Ответ от LLM (streaming):**
```
Вот функция для сортировки массива:

```typescript utils/sort.ts
function sortArray(arr: number[]): number[] {
  return arr.sort((a, b) => a - b);
}
```

Эта функция использует встроенный метод sort() с comparator function.
```

**Результат:** Текст отображается в GUI, пользователь видит кнопку "Apply" для применения кода.

---

## Pipeline 2: Agent Mode (Автономное Выполнение с Инструментами)

**Назначение:** Режим агента с полным доступом к инструментам. AI может самостоятельно читать файлы, редактировать код, запускать команды и выполнять многошаговые задачи.

**Основные файлы:**
- `extensions/cli/src/stream/handleToolCalls.ts` - обработка вызовов инструментов
- `extensions/cli/src/stream/streamChatResponse.ts` - оркестрация streaming
- `core/tools/callTool.ts` - выполнение инструментов
- `core/tools/definitions/` - определения всех инструментов

### Схема потока данных (Multi-Step Loop):

```
┌─────────────────┐
│ Пользователь    │
│ "Добавь тесты"  │
└────────┬────────┘
         │
         ▼
┌──────────────────────────────────────────────┐
│ Agent Mode Initialization                     │
│ - Системное сообщение: DEFAULT_AGENT_SYSTEM_ │
│   MESSAGE                                     │
│ - Регистрация инструментов                    │
│ - Конструирование промта                      │
└────────┬─────────────────────────────────────┘
         │
         ▼
┌──────────────────────────────────────────────┐
│ LLM Call #1                                   │
│ → "Нужно прочитать существующий код"          │
│ → Tool Call: readFile("src/utils.ts")         │
└────────┬─────────────────────────────────────┘
         │
         ▼
┌──────────────────────────────────────────────┐
│ Tool Execution Pipeline:                      │
│                                               │
│ 1. Validate Arguments                         │
│    - preprocessArgs() if defined              │
│    - Check required fields                    │
│                                               │
│ 2. Check Permissions                          │
│    - evaluateToolCallPolicy()                 │
│    - Request user approval if needed          │
│                                               │
│ 3. Execute Tool                               │
│    - callTool(tool, args, extras)             │
│    - Built-in or HTTP/MCP tool                │
│                                               │
│ 4. Return Results                             │
│    - ContextItem[] format                     │
│    - Add to chat history as role="tool"       │
└────────┬─────────────────────────────────────┘
         │
         │ [Tool Result: file contents...]
         ▼
┌──────────────────────────────────────────────┐
│ LLM Call #2                                   │
│ History:                                      │
│ - User: "Добавь тесты"                        │
│ - Assistant: [Tool Call: readFile]            │
│ - Tool: [File Contents]                       │
│                                               │
│ → "Теперь создам тестовый файл"               │
│ → Tool Call: createNewFile("tests/utils.     │
│   test.ts", contents)                         │
└────────┬─────────────────────────────────────┘
         │
         ▼
┌──────────────────────────────────────────────┐
│ Tool Execution #2                             │
│ - Validate filepath                           │
│ - Check permissions                           │
│ - Create file                                 │
│ - Return success                              │
└────────┬─────────────────────────────────────┘
         │
         │ [Tool Result: file created]
         ▼
┌──────────────────────────────────────────────┐
│ LLM Call #3                                   │
│ History:                                      │
│ - [All previous messages + tool results]      │
│                                               │
│ → "Тесты созданы! Вот что я сделал..."        │
│ → No more tool calls (text-only response)     │
└────────┬─────────────────────────────────────┘
         │
         ▼
┌─────────────────────────────────────────────┐
│ Termination                                  │
│ - Цикл завершается (нет новых tool calls)    │
│ - Финальный ответ отображается пользователю  │
└─────────────────────────────────────────────┘
```

### Parallel Tool Calls (Read-Only):

```
┌─────────────────┐
│ LLM Response    │
│ Multiple tools  │
└────────┬────────┘
         │
         ▼
     ┌───┴───┐
     │       │
     ▼       ▼
┌─────────┐ ┌─────────┐
│ readFile│ │grepSearch│  (Parallel execution)
│ file1   │ │ pattern  │
└────┬────┘ └────┬────┘
     │           │
     └─────┬─────┘
           │
           ▼ [Both results combined]
     ┌─────────────┐
     │ Next LLM    │
     │ Call        │
     └─────────────┘
```

### Пример полного цикла:

**Запрос:** "Добавь функцию для валидации email в utils.ts"

**Шаг 1 - LLM Response:**
```json
{
  "tool_calls": [{
    "function": {
      "name": "readFile",
      "arguments": {
        "filepath": "src/utils.ts"
      }
    }
  }]
}
```

**Шаг 2 - Tool Execution:**
```typescript
// callTool() выполняется
const result = await ide.readFile("src/utils.ts");
// Возвращает: ContextItem with file contents
```

**Шаг 3 - LLM Response (с историей):**
```json
{
  "tool_calls": [{
    "function": {
      "name": "multiEdit",
      "arguments": {
        "filepath": "src/utils.ts",
        "edits": [{
          "old_string": "// Utils module\nexport {",
          "new_string": "// Utils module\n\nexport function validateEmail(email: string): boolean {\n  const regex = /^[^\\s@]+@[^\\s@]+\\.[^\\s@]+$/;\n  return regex.test(email);\n}\n\nexport {"
        }]
      }
    }
  }]
}
```

**Шаг 4 - Tool Execution:**
```typescript
// multiEdit выполняется
// Файл обновляется
// Возвращает: Success message
```

**Шаг 5 - LLM Final Response:**
```
Я добавил функцию validateEmail в utils.ts. Она использует регулярное
выражение для проверки формата email адреса.
```

### Типы инструментов:

**Read-Only (можно вызывать параллельно):**
- `readFile` - чтение файла
- `grepSearch` - поиск по регулярному выражению
- `globSearch` - поиск файлов по паттерну
- `viewDiff` - просмотр git diff
- `viewRepoMap` - карта репозитория
- `codebaseTool` - семантический поиск

**Write Tools (только последовательно, не параллельно):**
- `editFile` - редактирование файла
- `multiEdit` - множественные правки
- `createNewFile` - создание файла
- `runTerminalCommand` - выполнение команды

### Обработка ошибок:

```
Tool Execution
      │
      ▼
  ┌─────────┐
  │ Error?  │
  └────┬────┘
       │
   Yes │ No
       │  │
       ▼  └──────> Success
┌──────────────┐
│ Error added  │
│ to history   │
│ as tool msg  │
└──────┬───────┘
       │
       ▼
┌──────────────┐
│ LLM sees     │
│ error and    │
│ can retry    │
└──────────────┘
```

---

## Pipeline 3: Plan Mode (Read-Only Исследование)

**Назначение:** Режим планирования для исследования кодовой базы без внесения изменений. AI может только читать и анализировать.

**Основные файлы:**
- Использует ту же инфраструктуру что и Agent Mode
- `core/llm/defaultSystemMessages.ts` - DEFAULT_PLAN_SYSTEM_MESSAGE

### Отличия от Agent Mode:

```
┌──────────────────────────────────┐
│ Plan Mode Restrictions           │
├──────────────────────────────────┤
│ ✓ readFile                       │
│ ✓ grepSearch                     │
│ ✓ globSearch                     │
│ ✓ viewDiff                       │
│ ✓ viewRepoMap                    │
│ ✓ codebaseTool                   │
│                                  │
│ ✗ editFile                       │
│ ✗ multiEdit                      │
│ ✗ createNewFile                  │
│ ✗ runTerminalCommand (write)     │
└──────────────────────────────────┘
```

**Системное сообщение:**
```
You are in plan mode.
Only use read-only tools.
Do not use any tools that would write to non-temporary files.
If the user wants to make changes, offer to switch to Agent mode.
```

---

## Pipeline 4: Autocomplete/FIM (Fill-In-the-Middle)

**Назначение:** Автодополнение кода в реальном времени на основе контекста.

**Основные файлы:**
- `core/autocomplete/CompletionProvider.ts` - главный провайдер
- `core/autocomplete/templating/index.ts` - конструирование промтов
- `core/autocomplete/generation/CompletionStreamer.ts` - streaming

### Схема потока:

```
┌──────────────────────────────────────────┐
│ Курсор движется / Пользователь печатает  │
└────────┬─────────────────────────────────┘
         │ (debounce ~100ms)
         ▼
┌──────────────────────────────────────────┐
│ Context Gathering                         │
│ - Текущий файл (prefix/suffix)           │
│ - Недавно открытые файлы                 │
│ - Git diff hunks                          │
│ - LSP definitions                         │
│ - Import statements                       │
└────────┬─────────────────────────────────┘
         │
         ▼
┌──────────────────────────────────────────┐
│ Prompt Construction                       │
│                                           │
│ Template (модель-зависимый):              │
│ CodeLlama: <PRE>prefix<SUF>suffix<MID>    │
│ DeepSeek: <|fim_begin|>...<|fim_end|>     │
│ Codestral: [SUFFIX]...[PREFIX]            │
│                                           │
│ + Recently opened files context           │
│ + Token limit enforcement                 │
└────────┬─────────────────────────────────┘
         │
         ▼
┌──────────────────────────────────────────┐
│ Model Inference (non-streaming)           │
│ - Multiline detection                     │
│ - Temperature: 0.1-0.3                    │
└────────┬─────────────────────────────────┘
         │
         ▼
┌──────────────────────────────────────────┐
│ Post-Processing                           │
│ - Remove code block markers               │
│ - Bracket matching                        │
│ - Trailing whitespace cleanup             │
│ - Single vs multiline formatting          │
└────────┬─────────────────────────────────┘
         │
         ▼
┌──────────────────────────────────────────┐
│ Display as Inline Suggestion              │
│ User: Tab to accept, Esc to reject        │
└───────────────────────────────────────────┘
```

**Пример FIM промта (CodeLlama):**
```
<PRE>
function calculateTotal(items) {
  let total = 0;
  for (const item of items) {
    total += |cursor|
<SUF>
  }
  return total;
}
<MID>
```

**Model Output:**
```
item.price * item.quantity;
```

---

## Pipeline 5: Next Edit AI (Predictive Editing)

**Назначение:** Предсказание следующего редактирования кода на основе истории изменений и контекста.

**Основные файлы:**
- `core/nextEdit/NextEditProvider.ts` - провайдер
- `core/nextEdit/providers/InstinctNextEditProvider.ts` - Instinct
- `core/nextEdit/providers/MercuryCoderNextEditProvider.ts` - Mercury

### Схема (Instinct Model):

```
┌──────────────────────────────────────────┐
│ Пользователь редактирует код              │
│ - Делает несколько изменений              │
│ - Курсор в определенной позиции           │
└────────┬─────────────────────────────────┘
         │
         ▼
┌──────────────────────────────────────────┐
│ Context Building                          │
│                                           │
│ ### Context:                              │
│ <|context_file|> related/file.ts          │
│ <|snippet|> ...code...                    │
│                                           │
│ ### User Edits: (recent → old)            │
│ + added line                              │
│ - removed line                            │
│                                           │
│ ### User Excerpt:                         │
│ <|editable_region_start|>                 │
│ current code                              │
│ <|user_cursor_is_here|>                   │
│ <|editable_region_end|>                   │
└────────┬─────────────────────────────────┘
         │
         ▼
┌──────────────────────────────────────────┐
│ Instinct Model Inference                  │
│ System: INSTINCT_SYSTEM_PROMPT            │
│ User: "Predict next edit..."              │
└────────┬─────────────────────────────────┘
         │
         ▼
┌──────────────────────────────────────────┐
│ Model Output (только код в editable       │
│ region, без тегов)                        │
│                                           │
│ Predicted next changes...                 │
└────────┬─────────────────────────────────┘
         │
         ▼
┌──────────────────────────────────────────┐
│ Diff Generation & Display                 │
│ - Сравнивает с текущим кодом              │
│ - Показывает как inline suggestion        │
└───────────────────────────────────────────┘
```

**Ключевые отличия моделей:**

| Особенность | Instinct | Mercury Coder |
|------------|----------|---------------|
| Editable Region | Маркеры `<|editable_region_start/end|>` | Теги `<|code_to_edit|>` |
| History Format | Unified diff (recent → old) | Unified diff (old → recent) |
| Output | Только код | Код + теги |
| Line Numbers | Нет | Да (#\|) |
| Context Files | `<|context_file|>` + `<|snippet|>` | `<|recently_viewed_code_snippets|>` |

---

## Pipeline 6: Slash Commands Execution

**Назначение:** Выполнение специализированных команд с предопределенными промтами.

**Основные файлы:**
- `core/commands/slash/built-in-legacy/` - встроенные команды
- `core/commands/slash/customSlashCommand.ts` - кастомные команды
- `core/llm/streamChat.ts` - точка входа

### Схема:

```
┌──────────────────────────────────────┐
│ Пользователь вводит: "/commit"       │
└────────┬─────────────────────────────┘
         │
         ▼
┌──────────────────────────────────────┐
│ Command Detection                     │
│ - Проверка в config.slashCommands     │
│ - Резолв команды                      │
└────────┬─────────────────────────────┘
         │
         ▼
┌──────────────────────────────────────┐
│ Command Execution                     │
│                                       │
│ Пример: /commit                       │
│ 1. Получить git diff                  │
│ 2. Построить промт:                   │
│    "Generate commit message..."       │
│ 3. Вызвать LLM                        │
│ 4. Стримить результат                 │
└────────┬─────────────────────────────┘
         │
         ▼
┌──────────────────────────────────────┐
│ Output Streaming                      │
│ - Результат выводится чанками         │
│ - Логирование в PromptLog             │
└──────────────────────────────────────┘
```

**Примеры команд:**

| Команда | Промт | Вход |
|---------|-------|------|
| `/commit` | "Generate commit message..." | git diff |
| `/review` | "Review code focusing on..." | Выделенный код |
| `/issue` | "Generate GitHub issue..." | Описание проблемы |
| `/onboard` | "Onboard new developer..." | Структура проекта |

---

## Pipeline 7: Code Editing (editFile & multiEdit)

**Назначение:** Применение изменений к файлам двумя способами - через AI streaming diff или точные find-replace операции.

### 7A. editFile Tool (AI-Generated Diff)

```
┌──────────────────────────────────────┐
│ Tool Call: editFile                   │
│ {                                     │
│   filepath: "src/app.ts",             │
│   changes: "// ... existing\nNEW CODE│
│            \n// ... rest"             │
│ }                                     │
└────────┬─────────────────────────────┘
         │
         ▼
┌──────────────────────────────────────┐
│ streamDiffLines()                     │
│                                       │
│ 1. Read original file                 │
│ 2. Construct edit prompt:             │
│    "Prefix: ...existing code          │
│     Highlighted: OLD CODE             │
│     Suffix: ...rest                   │
│     Rewrite highlighted to: NEW CODE" │
└────────┬─────────────────────────────┘
         │
         ▼
┌──────────────────────────────────────┐
│ LLM Streaming                         │
│ - Generates new code line by line     │
│ - Filters code blocks, English text   │
└────────┬─────────────────────────────┘
         │
         ▼
┌──────────────────────────────────────┐
│ Myers Diff Algorithm                  │
│ - Сравнивает старый vs новый код      │
│ - Генерирует unified diff             │
│ - Стримит diff построчно              │
└────────┬─────────────────────────────┘
         │
         ▼
┌──────────────────────────────────────┐
│ Apply to Editor                       │
│ - Inline decorations                  │
│ - Accept/Reject UI                    │
└──────────────────────────────────────┘
```

### 7B. multiEdit Tool (Find-Replace)

```
┌──────────────────────────────────────┐
│ Tool Call: multiEdit                  │
│ {                                     │
│   filepath: "src/utils.ts",           │
│   edits: [                            │
│     {                                 │
│       old_string: "const x = 1",      │
│       new_string: "const x = 2"       │
│     },                                │
│     {                                 │
│       old_string: "oldFunc()",        │
│       new_string: "newFunc()",        │
│       replace_all: true               │
│     }                                 │
│   ]                                   │
│ }                                     │
└────────┬─────────────────────────────┘
         │
         ▼
┌──────────────────────────────────────┐
│ preprocessArgs()                      │
│                                       │
│ 1. Read file contents                 │
│ 2. Validate all edits:                │
│    - old_string exists?               │
│    - old_string ≠ new_string?         │
│    - Exact match (включая whitespace)?│
└────────┬─────────────────────────────┘
         │
         ▼
┌──────────────────────────────────────┐
│ Execute Sequentially                  │
│                                       │
│ fileContents = original               │
│ for each edit:                        │
│   fileContents = replace(             │
│     fileContents,                     │
│     edit.old_string,                  │
│     edit.new_string,                  │
│     edit.replace_all                  │
│   )                                   │
└────────┬─────────────────────────────┘
         │
         ▼
┌──────────────────────────────────────┐
│ Atomic Application                    │
│ - Все правки успешны → применить      │
│ - Любая ошибка → откатить все         │
│ - Записать новый контент файла        │
└──────────────────────────────────────┘
```

**Сравнение:**

| Особенность | editFile | multiEdit |
|-------------|----------|-----------|
| Подход | AI генерирует diff | Точные find-replace |
| Точность | Может варьироваться | 100% детерминированно |
| Гибкость | Умные изменения | Точные замены |
| Streaming | Да | Нет |
| Использование | Сложные правки | Простые замены |
| Параллельность | Нет | Нет |

---

## Итоговая Схема Взаимодействия

```
┌─────────────────────────────────────────────────────────┐
│                     USER INPUT                           │
└────────────┬────────────────────────────────────────────┘
             │
     ┌───────┴────────┐
     │                │
     ▼                ▼
┌─────────┐      ┌─────────────┐
│  Chat   │      │   Agent     │
│  Mode   │      │   Mode      │
│         │      │  ┌──────┐   │
│  Text   │      │  │Tools │   │
│  Only   │      │  └──┬───┘   │
│         │      │     │       │
│  Apply  │      │     ▼       │
│  Button │      │  Multi-     │
│         │      │  Step       │
└────┬────┘      └──────┬──────┘
     │                  │
     │                  ▼
     │           ┌────────────┐
     │           │ Read Tools │
     │           │ Write Tools│
     │           │ Bash Tools │
     │           └──────┬─────┘
     │                  │
     └──────────┬───────┘
                │
                ▼
         ┌─────────────┐
         │   Result    │
         │   Display   │
         └─────────────┘

Parallel Processes:
┌──────────────┐  ┌──────────────┐  ┌──────────────┐
│ Autocomplete │  │  Next Edit   │  │    Slash     │
│   (typing)   │  │  (predicts)  │  │  Commands    │
└──────────────┘  └──────────────┘  └──────────────┘
```

---

## Глоссарий

**FIM (Fill-In-the-Middle)** - Техника автодополнения, где модель получает код до и после курсора и генерирует код между ними.

**Tool Call** - Вызов функции/инструмента AI моделью для выполнения действия (чтение файла, редактирование, и т.д.).

**Streaming** - Инкрементальная отправка данных чанками вместо ожидания полного ответа.

**Context Items** - Элементы контекста (файлы, фрагменты кода), передаваемые в промт.

**Lazy Comments** - Плейсхолдеры типа `// ... existing code ...` для сокращения вывода кода.

**Diff** - Различия между двумя версиями файла, показывающие добавления/удаления.

**Atomic Operation** - Операция, которая либо выполняется полностью, либо не выполняется вовсе.

**Read-Only Tools** - Инструменты, которые только читают данные без изменений.

**Editable Region** - Область кода, которую AI может редактировать в Next Edit mode.

---
