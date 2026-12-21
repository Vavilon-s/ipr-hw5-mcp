# Отчет по ДЗ 5

Я нарешал на **10**

## 4. Готовый инструмент на localhost

- `initialize`: файл requests/initialize.json находится в корне папки mcp_server

### Запрос
```bash
curl -i -XPOST http://127.0.0.1:8000/mcp \
-H 'Content-Type: application/json' \
-H 'Accept: application/json, text/event-stream' \
-d @requests/initialize.json
```
### Ответ
```json
date: Mon, 21 Dec 2026 11:48:56 GMT
server: uvicorn
content-type: application/json
content-length: 275

{"jsonrpc":"2.0","id":1,"result":{"capabilities":{"prompts":{"listChanged":false},"resources":{"listChanged":false,"subscribe":false},"tools":{"listChanged":false}},"protocolVersion":"2025-11-25","serverInfo":{"name":"Клубное расписание","version":"0.1.0"}}}%
```

---

- `notifications/initialized`: файл requests/initialized.json находится в корне папки mcp_server
### Команда:
  ```bash
curl -i -XPOST http://127.0.0.1:8000/mcp \
-H 'Content-Type: application/json' \
-H 'Accept: application/json, text/event-stream' \
-H 'MCP-Protocol-Version: 2025-11-25' \
-d @requests/initialized.json
 ```
   
### Ответ:
   ```json
HTTP/1.1 202 Accepted
date: Mon, 21 Dec 2026 12:07:04 GMT
server: uvicorn
content-type: application/json
content-length: 0
```

---

- `tools/list`: файл requests/tools.json находится в корне папки mcp_server
### Комманда:
```bash
curl -i -XPOST http://127.0.0.1:8000/mcp \
-H 'Content-Type: application/json' \
-H 'Accept: application/json, text/event-stream' \
-H 'MCP-Protocol-Version: 2025-11-25' \
-d @requests/tools.json
```

### Ответ:
```json
HTTP/1.1 200 OK
date: Mon, 21 Dec 2026 12:11:50 GMT
server: uvicorn
content-type: application/json
content-length: 334

{"jsonrpc":"2.0","id":1,"result":{"tools":[{"description":"Проверить связь с сервером","inputSchema":{"properties":{},"type":"object","title":"pingArguments"},"name":"ping","outputSchema":{"properties":{"result":{"title":"Result","type":"string"}},"required":["result"],"type":"object","title":"pingOutput"}}]}}%                                                                                          
```

---

- `tools/call`: файл call_tools/initialized.json находится в корне папки mcp_server
### Комманда:
```bash
curl -i -XPOST http://127.0.0.1:8000/mcp \
-H 'Content-Type: application/json' \
-H 'Accept: application/json, text/event-stream' \
-H 'MCP-Protocol-Version: 2025-11-25' \
-d @requests/call_tools.json
```

### Ответ:
```json
{"jsonrpc":"2.0","id":2,"result":{"content":[{"text":"pong","type":"text"}],"isError":false,"structuredContent":{"result":"pong"}}} 
```

- На что я посмотрел в `inputSchema`, чтобы выбрать аргументы: я посмотрел на name, чтобы узнать название инструмента и проверил properties - он оказался пустой, следовательн осервер не ожидает никаких аргументов у этого инструмента

## 6. Поиск аудитории на localhost

- Вывод тестов:
```bash
Konstantin@MacBook-Air-Kostin starter % .venv/bin/python -m unittest discover -s tests -v
test_all_clubs (test_lookup.LookupTests.test_all_clubs) ... ok
test_lookup_is_case_sensitive (test_lookup.LookupTests.test_lookup_is_case_sensitive) ... ok
test_unknown_club (test_lookup.LookupTests.test_unknown_club) ... ok
test_ping (test_ping.PingTests.test_ping) ... ok

----------------------------------------------------------------------
Ran 4 tests in 0.000s

OK
```
- Список инструментов после регистрации поиска:
  ```json
  {"jsonrpc":"2.0","id":1,"result":{"tools":[{"description":"Проверить связь с сервером","inputSchema":{"properties":{},"type":"object","title":"pingArguments"},"name":"ping","outputSchema":{"properties":{"result":{"title":"Result","type":"string"}},"required":["result"],"type":"object","title":"pingOutput"}},{"description":"Найти аудиторию клуба по точному идентификатору","inputSchema":{"properties":{"club_id":{"title":"Club Id","type":"string"}},"required":["club_id"],"type":"object","title":"lookup_club_roomArguments"},"name":"lookup_club_room","outputSchema":{"properties":{"result":{"title":"Result","type":"string"}},"required":["result"],"type":"object","title":"lookup_club_roomOutput"}}]}}%    
  ```

- Мои вызовы для `orbit` и `ORBIT` и оба результата:
### Вызов orbit:
```bash
Konstantin@MacBook-Air-Kostin mcp_server % curl -i -XPOST http://127.0.0.1:8000/mcp \
-H 'Content-Type: application/json' \
-H 'Accept: application/json' \
-H 'MCP-Protocol-Version: 2025-11-25' \
-d '{
  "jsonrpc": "2.0",
  "id": 2,
  "method": "tools/call",
  "params": {
    "name": "lookup_club_room",
    "arguments": {"club_id": "orbit"}
  }
}'
```

### Результат:
```json
HTTP/1.1 200 OK
date: Mon, 21 Dec 2026 12:52:25 GMT
server: uvicorn
content-type: application/json
content-length: 135

{"jsonrpc":"2.0","id":2,"result":{"content":[{"text":"Б-204","type":"text"}],"isError":false,"structuredContent":{"result":"Б-204"}}}%Konstantin@MacBook-Air-Kostin mcp_server % 
```

### Вызов ORBIT:
```bash
Konstantin@MacBook-Air-Kostin mcp_server % curl -i -XPOST http://127.0.0.1:8000/mcp \
-H 'Content-Type: application/json' \
-H 'Accept: application/json' \
-H 'MCP-Protocol-Version: 2025-11-25' \
-d '{
  "jsonrpc": "2.0",
  "id": 2,
  "method": "tools/call",
  "params": {
    "name": "lookup_club_room",
    "arguments": {"club_id": "ORBIT"}
  }
}'
```

### результат:
```json
HTTP/1.1 200 OK
date: Mon, 21 Dec 2026 12:57:39 GMT
server: uvicorn
content-type: application/json
content-length: 175

{"jsonrpc":"2.0","id":2,"result":{"content":[{"text":"Клуб не найден","type":"text"}],"isError":false,"structuredContent":{"result":"Клуб не найден"}}}% 
```

## 8. Контейнер на ВМ

### Мои команды сборки и запуска:
```bash
Konstantin@MacBook-Air-Kostin starter % docker build -t mcp_hw .
[+] Building 15.0s (10/10) FINISHED                                                                              docker:desktop-linux
Konstantin@MacBook-Air-Kostin starter % docker run -d --name mcp_server -p 127.0.0.1:8000:8000 mcp_hw 
e251de915c4b4531534d71d06d6c8a9557c55ec6775c255eabde70520b8de26a
Konstantin@MacBook-Air-Kostin starter % docker logs mcp_server
INFO:     Started server process [1]
INFO:     Waiting for application startup.
StreamableHTTP session manager started
INFO:     Application startup complete.
INFO:     Uvicorn running on http://0.0.0.0:8000 (Press CTRL+C to quit)
Konstantin@MacBook-Air-Kostin starter % 
```

### Вывод одного сеанса на ВМ: `docker ps`, список инструментов и вызов поиска с результатом:
```bash
Konstantin@MacBook-Air-Kostin starter % docker ps
CONTAINER ID   IMAGE     COMMAND                  CREATED          STATUS          PORTS                      NAMES
e251de915c4b   mcp_hw    "python server.py --…"   11 seconds ago   Up 10 seconds   127.0.0.1:8000->8000/tcp   mcp_server
```
 #### Получение списка инструментов:
```bash
 Konstantin@MacBook-Air-Kostin mcp_server % curl -i -XPOST http://127.0.0.1:8000/mcp \
-H 'Content-Type: application/json' \
-H 'Accept: application/json, text/event-stream' \
-H 'MCP-Protocol-Version: 2025-11-25' \
-d @requests/tools.json
```

```json
HTTP/1.1 200 OK
date: Mon, 21 Dec 2026 13:27:42 GMT
server: uvicorn
content-type: application/json
content-length: 767

{"jsonrpc":"2.0","id":1,"result":{"tools":[{"description":"Проверить связь с сервером","inputSchema":{"properties":{},"type":"object","title":"pingArguments"},"name":"ping","outputSchema":{"properties":{"result":{"title":"Result","type":"string"}},"required":["result"],"type":"object","title":"pingOutput"}},{"description":"Найти аудиторию клуба по точному идентификатору","inputSchema":{"properties":{"club_id":{"title":"Club Id","type":"string"}},"required":["club_id"],"type":"object","title":"lookup_club_roomArguments"},"name":"lookup_club_room","outputSchema":{"properties":{"result":{"title":"Result","type":"string"}},"required":["result"],"type":"object","title":"lookup_club_roomOutput"}}]}}
```

#### Вызов поиска и результат:
```bash
Konstantin@MacBook-Air-Kostin mcp_server % curl -i -XPOST http://127.0.0.1:8000/mcp \
-H 'Content-Type: application/json' \
-H 'Accept: application/json' \
-H 'MCP-Protocol-Version: 2025-11-25' \
-d '{
  "jsonrpc": "2.0",
  "id": 2,
  "method": "tools/call",
  "params": {
    "name": "lookup_club_room",
    "arguments": {"club_id": "orbit"}
  }
}'
```

```json
HTTP/1.1 200 OK
date: Mon, 21 Dec 2026 13:34:16 GMT
server: uvicorn
content-type: application/json
content-length: 135

{"jsonrpc":"2.0","id":2,"result":{"content":[{"text":"Б-204","type":"text"}],"isError":false,"structuredContent":{"result":"Б-204"}}}%Konstantin@MacBook-Air-Kostin mcp_server % 
```




## 10. Вопрос ассистенту

- Название клиента и способ подключения к серверу на ВМ (без секретов):
клиент - OpebAI Codex
MCP-сервер запущен локально в Docker-контейнере.
Подключение выполнено через настройки MCP Servers в Codex
с использованием транспорта Streamable HTTP.

- Имя сервера: clubs
- URL: http://127.0.0.1:8000/mcp
- Версия протокола MCP: 2025-11-25
- Проброс портов Docker: 127.0.0.1:8000:8000


- Запись диалога или скриншоты: вопрос, имя вызванного инструмента, аргументы, результат, итоговый ответ:

https://github.com/user-attachments/assets/904dad28-f4ff-4499-ab4d-bfab315ae760


