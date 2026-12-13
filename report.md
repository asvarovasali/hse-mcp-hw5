# Отчёт по ДЗ 5. MCP-инструмент поиска аудитории

**ФИО** — Асваров Асали Абилович  
**Ожидаемая оценка** — 6 баллов

## Запуск

Из корня архива:

```bash
cd starter
python3.14 -m venv .venv
.venv/bin/python -m pip install -r requirements.txt
.venv/bin/python server.py --host 127.0.0.1 --port 8000
```

Проверки выполнены на Python 3.14.10. В блоках ниже `HTTP ...` — строка статуса, которую добавляет `curl --write-out`. JSON отформатирован для чтения.

## 4. Готовый инструмент на localhost

Первый обмен выполнен с исходным сервером курса, в котором зарегистрирован только `ping`.

### initialize

```bash
curl --silent --show-error --max-time 5 --write-out '\nHTTP %{http_code}\n' \
  --header 'Content-Type: application/json' \
  --header 'Accept: application/json, text/event-stream' \
  --data '{"jsonrpc":"2.0","method":"initialize","id":1,"params":{"protocolVersion":"2025-11-25","capabilities":{},"clientInfo":{"name":"clubs-curl","version":"1.0"}}}' \
  http://127.0.0.1:8000/mcp
```

```text
{
  "jsonrpc": "2.0",
  "id": 1,
  "result": {
    "capabilities": {
      "prompts": {
        "listChanged": false
      },
      "resources": {
        "listChanged": false,
        "subscribe": false
      },
      "tools": {
        "listChanged": false
      }
    },
    "protocolVersion": "2025-11-25",
    "serverInfo": {
      "name": "Клубное расписание",
      "version": "0.1.0"
    }
  }
}
HTTP 200
```

### notifications/initialized

```bash
curl --silent --show-error --max-time 5 --write-out '\nHTTP %{http_code}\n' \
  --header 'Content-Type: application/json' \
  --header 'Accept: application/json, text/event-stream' \
  --header 'MCP-Protocol-Version: 2025-11-25' \
  --data '{"jsonrpc":"2.0","method":"notifications/initialized"}' \
  http://127.0.0.1:8000/mcp
```

```text
HTTP 202
```

### tools/list

```bash
curl --silent --show-error --max-time 5 --write-out '\nHTTP %{http_code}\n' \
  --header 'Content-Type: application/json' \
  --header 'Accept: application/json, text/event-stream' \
  --header 'MCP-Protocol-Version: 2025-11-25' \
  --data '{"jsonrpc":"2.0","method":"tools/list","id":2}' \
  http://127.0.0.1:8000/mcp
```

```text
{
  "jsonrpc": "2.0",
  "id": 2,
  "result": {
    "tools": [
      {
        "description": "Проверить связь с сервером",
        "inputSchema": {
          "properties": {},
          "type": "object",
          "title": "pingArguments"
        },
        "name": "ping",
        "outputSchema": {
          "properties": {
            "result": {
              "title": "Result",
              "type": "string"
            }
          },
          "required": [
            "result"
          ],
          "type": "object",
          "title": "pingOutput"
        }
      }
    ]
  }
}
HTTP 200
```

### tools/call для ping

```bash
curl --silent --show-error --max-time 5 --write-out '\nHTTP %{http_code}\n' \
  --header 'Content-Type: application/json' \
  --header 'Accept: application/json, text/event-stream' \
  --header 'MCP-Protocol-Version: 2025-11-25' \
  --data '{"jsonrpc":"2.0","method":"tools/call","id":3,"params":{"name":"ping","arguments":{}}}' \
  http://127.0.0.1:8000/mcp
```

```text
{
  "jsonrpc": "2.0",
  "id": 3,
  "result": {
    "content": [
      {
        "text": "pong",
        "type": "text"
      }
    ],
    "isError": false,
    "structuredContent": {
      "result": "pong"
    }
  }
}
HTTP 200
```

Сервер согласовал версию `2025-11-25`. У уведомления `notifications/initialized` нет `id`, поэтому ответ — HTTP 202 с пустым телом. У `ping` в `inputSchema` объект с пустым `properties` и без обязательных полей, поэтому в вызове передан `"arguments": {}`.

## 6. Поиск аудитории на localhost

В `starter/tools.py` поиск сравнивает `club_id` с идентификатором в расписании посимвольно, с учётом регистра. При совпадении он возвращает `room`. При отсутствии совпадения функция возвращает строку `Клуб не найден`. В `starter/server.py` функция зарегистрирована через `mcp.tool()`.

### Тесты

```bash
.venv/bin/python -m unittest discover -s tests -v
```

```text
test_all_clubs (test_lookup.LookupTests.test_all_clubs) ... ok
test_lookup_is_case_sensitive (test_lookup.LookupTests.test_lookup_is_case_sensitive) ... ok
test_unknown_club (test_lookup.LookupTests.test_unknown_club) ... ok
test_ping (test_ping.PingTests.test_ping) ... ok

----------------------------------------------------------------------
Ran 4 tests in 0.001s

OK
```

После перезапуска сервера с изменённым кодом повторены `initialize` и `notifications/initialized`. Схема поиска требует строковый аргумент `club_id`. Оба вызова ниже вернули `isError: false`, включая случай с отсутствующим клубом.

### tools/list после регистрации

```bash
curl --silent --show-error --max-time 5 --write-out '\nHTTP %{http_code}\n' \
  --header 'Content-Type: application/json' \
  --header 'Accept: application/json, text/event-stream' \
  --header 'MCP-Protocol-Version: 2025-11-25' \
  --data '{"jsonrpc":"2.0","method":"tools/list","id":2}' \
  http://127.0.0.1:8000/mcp
```

```text
{
  "jsonrpc": "2.0",
  "id": 2,
  "result": {
    "tools": [
      {
        "description": "Проверить связь с сервером",
        "inputSchema": {
          "properties": {},
          "type": "object",
          "title": "pingArguments"
        },
        "name": "ping",
        "outputSchema": {
          "properties": {
            "result": {
              "title": "Result",
              "type": "string"
            }
          },
          "required": [
            "result"
          ],
          "type": "object",
          "title": "pingOutput"
        }
      },
      {
        "description": "Найти аудиторию клуба по точному идентификатору",
        "inputSchema": {
          "properties": {
            "club_id": {
              "title": "Club Id",
              "type": "string"
            }
          },
          "required": [
            "club_id"
          ],
          "type": "object",
          "title": "lookup_club_roomArguments"
        },
        "name": "lookup_club_room",
        "outputSchema": {
          "properties": {
            "result": {
              "title": "Result",
              "type": "string"
            }
          },
          "required": [
            "result"
          ],
          "type": "object",
          "title": "lookup_club_roomOutput"
        }
      }
    ]
  }
}
HTTP 200
```

### Вызов для orbit

```bash
curl --silent --show-error --max-time 5 --write-out '\nHTTP %{http_code}\n' \
  --header 'Content-Type: application/json' \
  --header 'Accept: application/json, text/event-stream' \
  --header 'MCP-Protocol-Version: 2025-11-25' \
  --data '{"jsonrpc":"2.0","method":"tools/call","id":3,"params":{"name":"lookup_club_room","arguments":{"club_id":"orbit"}}}' \
  http://127.0.0.1:8000/mcp
```

```text
{
  "jsonrpc": "2.0",
  "id": 3,
  "result": {
    "content": [
      {
        "text": "Б-204",
        "type": "text"
      }
    ],
    "isError": false,
    "structuredContent": {
      "result": "Б-204"
    }
  }
}
HTTP 200
```

### Вызов для ORBIT

```bash
curl --silent --show-error --max-time 5 --write-out '\nHTTP %{http_code}\n' \
  --header 'Content-Type: application/json' \
  --header 'Accept: application/json, text/event-stream' \
  --header 'MCP-Protocol-Version: 2025-11-25' \
  --data '{"jsonrpc":"2.0","method":"tools/call","id":4,"params":{"name":"lookup_club_room","arguments":{"club_id":"ORBIT"}}}' \
  http://127.0.0.1:8000/mcp
```

```text
{
  "jsonrpc": "2.0",
  "id": 4,
  "result": {
    "content": [
      {
        "text": "Клуб не найден",
        "type": "text"
      }
    ],
    "isError": false,
    "structuredContent": {
      "result": "Клуб не найден"
    }
  }
}
HTTP 200
```
