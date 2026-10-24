## Эндпоинты

| Метод | Путь | Назначение | Статус |
|---|---|---|---|
| GET | `/health` | Проверить доступность сервера | реализован |
| GET | `/api/v1/modes` | Получить список режимов | реализован |
| POST | `/api/v1/text/process` | Обработать текст в режиме `SHORT_SUMMARY` | реализован в задаче #8 |


### Пример обработки текста

Запустите сервер с заполненными `LLM_PROVIDER`, `LLM_MODEL`, `LLM_BASE_URL` и `LLM_API_KEY` в локальном `.env`.

В отдельном окне Windows PowerShell выполните:

```powershell
$requestJson = '{"text":"Photosynthesis converts light energy into chemical energy. Plants use water and carbon dioxide and release oxygen.","mode":"SHORT_SUMMARY"}'

$requestJson | curl.exe -i --max-time 90 `
    "http://localhost:8080/api/v1/text/process" `
    -H "Content-Type: application/json" `
    --data-binary "@-"
```

Ожидается HTTP `200`. Пример полученного ответа:

```json
{
  "mode": "SHORT_SUMMARY",
  "result": "Фотосинтез преобразует световую энергию в химическую. Растения используют воду и углекислый газ, выделяя кислород."
}
```

Формулировка результата может отличаться.

### Ошибки

| Код | Причина |
|---|---|
| `400` | Некорректный запрос или неподдерживаемый режим |
| `413` | Текст длиннее 10000 Unicode-символов |
| `502` | Ошибка или таймаут LLM-провайдера |

Ошибки возвращаются в формате `application/problem+json` согласно контракту. После ошибки LLM сервер продолжает работать.

Пример запроса проверен на Windows PowerShell.