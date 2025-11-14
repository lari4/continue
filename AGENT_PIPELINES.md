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
