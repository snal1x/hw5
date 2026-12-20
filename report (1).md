- `initialize`: моя команда и ответ

  ```
  curl -sS -i http://127.0.0.1:8000/mcp \
    -H 'Content-Type: application/json' \
    -H 'Accept: application/json, text/event-stream' \
    --data '{
      "jsonrpc": "2.0",
      "id": 1,
      "method": "initialize",
      "params": {
        "protocolVersion": "2025-11-25",
        "capabilities": {},
        "clientInfo": {"name": "hw5-curl", "version": "1.0"}
      }
    }'
  ```

  ```
  HTTP/1.1 200 OK
  date: Sun, 20 Dec 2026 17:52:27 GMT
  server: uvicorn
  content-type: application/json
  content-length: 275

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
  ```

- `notifications/initialized`: моя команда и HTTP-статус

  ```
  curl -sS -i http://127.0.0.1:8000/mcp \
    -H 'Content-Type: application/json' \
    -H 'Accept: application/json, text/event-stream' \
    -H 'MCP-Protocol-Version: 2025-11-25' \
    --data '{"jsonrpc": "2.0", "method": "notifications/initialized"}'
  ```

  ```
  HTTP/1.1 202 Accepted
  date: Sun, 20 Dec 2026 17:52:39 GMT
  server: uvicorn
  content-type: application/json
  content-length: 0
  ```

- `tools/list`: моя команда и ответ

  ```
  curl -sS -i http://127.0.0.1:8000/mcp \
    -H 'Content-Type: application/json' \
    -H 'Accept: application/json, text/event-stream' \
    -H 'MCP-Protocol-Version: 2025-11-25' \
    --data '{"jsonrpc": "2.0", "id": 2, "method": "tools/list", "params": {}}'
  ```

  ```
  HTTP/1.1 200 OK
  date: Sun, 20 Dec 2026 17:52:39 GMT
  server: uvicorn
  content-type: application/json
  content-length: 334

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
  ```

- `tools/call`: моя команда и ответ

  ```
  curl -sS -i http://127.0.0.1:8000/mcp \
    -H 'Content-Type: application/json' \
    -H 'Accept: application/json, text/event-stream' \
    -H 'MCP-Protocol-Version: 2025-11-25' \
    --data '{
      "jsonrpc": "2.0",
      "id": 3,
      "method": "tools/call",
      "params": {"name": "ping", "arguments": {}}
    }'
  ```

  ```
  HTTP/1.1 200 OK
  date: Sun, 20 Dec 2026 17:52:45 GMT
  server: uvicorn
  content-type: application/json
  content-length: 131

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
  ```

- На что я посмотрел в `inputSchema`, чтобы выбрать аргументы:

  У `ping` нет обязательных параметров (`required` отсутствует), поэтому я передал `"arguments": {}`.
