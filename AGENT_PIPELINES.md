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
