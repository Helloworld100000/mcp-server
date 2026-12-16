# Отчет по ДЗ 5

Я нарешал на **10**

## 4. Готовый инструмент на localhost

- `initialize`: 

**Команда:**

artem@MacBook-Air-Artem starter % curl -i http://127.0.0.1:8000/mcp \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json, text/event-stream' \
  --data '{"jsonrpc":"2.0","id":1,"method":"initialize","params":{"protocolVersion":"2025-11-25","capabilities":{},"clientInfo":{"name":"curl-client","version":"1.0"}}}'

**Ответ:**

HTTP/1.1 200 OK
date: Wed, 16 Dec 2026 16:14:40 GMT
server: uvicorn
content-type: application/json
content-length: 275
{"jsonrpc":"2.0","id":1,"result":{"capabilities":{"prompts":{"listChanged":false},"resources":{"listChanged":false,"subscribe":false},"tools":{"listChanged":false}},"protocolVersion":"2025-11-25","serverInfo":{"name":"Клубное расписание","version":"0.1.0"}}}%  

- `notifications/initialized`: 

**Команда:**

artem@MacBook-Air-Artem starter % curl -i http://127.0.0.1:8000/mcp \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json, text/event-stream' \
  --data '{"jsonrpc":"2.0","method":"notifications/initialized"}'

**Ответ:**

HTTP/1.1 202 Accepted
date: Wed, 16 Dec 2026 16:15:56 GMT
server: uvicorn
content-type: application/json
content-length: 0

- `tools/list`: 

**Команда:**

artem@MacBook-Air-Artem starter % curl -i http://127.0.0.1:8000/mcp \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json, text/event-stream' \
  --data '{"jsonrpc":"2.0","id":2,"method":"tools/list","params":{}}'

**Ответ:**

HTTP/1.1 200 OK
date: Wed, 16 Dec 2026 16:15:26 GMT
server: uvicorn
content-type: application/json
content-length: 334

{"jsonrpc":"2.0","id":2,"result":{"tools":[{"description":"Проверить связь с сервером","inputSchema":{"properties":{},"type":"object","title":"pingArguments"},"name":"ping","outputSchema":{"properties":{"result":{"title":"Result","type":"string"}},"required":["result"],"type":"object","title":"pingOutput"}}]}}%  

- `tools/call`: 

**Команда:**

artem@MacBook-Air-Artem starter % curl -i http://127.0.0.1:8000/mcp \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json, text/event-stream' \
  --data '{"jsonrpc":"2.0","id":3,"method":"tools/call","params":{"name":"ping","arguments":{}}}'

**Ответ:**

HTTP/1.1 200 OK
date: Wed, 16 Dec 2026 16:15:41 GMT
server: uvicorn
content-type: application/json
content-length: 131
{"jsonrpc":"2.0","id":3,"result":{"content":[{"text":"pong","type":"text"}],"isError":false,"structuredContent":{"result":"pong"}}}%  
- На что я посмотрел в `inputSchema`, чтобы выбрать аргументы: На поле properties: оно пустое, поэтому аргументы не нужны

## 6. Поиск аудитории на localhost

- Вывод тестов:

artem@MacBook-Air-Artem starter % .venv/bin/python -m unittest discover -s tests -v
test_all_clubs (test_lookup.LookupTests.test_all_clubs) ... ok
test_lookup_is_case_sensitive (test_lookup.LookupTests.test_lookup_is_case_sensitive) ... ok
test_unknown_club (test_lookup.LookupTests.test_unknown_club) ... ok
test_ping (test_ping.PingTests.test_ping) ... ok

----------------------------------------------------------------------
Ran 4 tests in 0.000s

OK
- Список инструментов после регистрации поиска:

{"jsonrpc":"2.0","id":4,"result":{"tools":[{"description":"Проверить связь с сервером","inputSchema":{"properties":{},"type":"object","title":"pingArguments"},"name":"ping","outputSchema":{"properties":{"result":{"title":"Result","type":"string"}},"required":["result"],"type":"object","title":"pingOutput"}},{"description":"Найти аудиторию клуба по точному идентификатору","inputSchema":{"properties":{"club_id":{"title":"Club Id","type":"string"}},"required":["club_id"],"type":"object","title":"lookup_club_roomArguments"},"name":"lookup_club_room","outputSchema":{"properties":{"result":{"title":"Result","type":"string"}},"required":["result"],"type":"object","title":"lookup_club_roomOutput"}}]}}
- Мои вызовы для `orbit` и `ORBIT` и оба результата:
**orbit:**

curl -i http://127.0.0.1:8000/mcp \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json, text/event-stream' \
  --data '{"jsonrpc":"2.0","id":5,"method":"tools/call","params":{"name":"lookup_club_room","arguments":{"club_id":"orbit"}}}'

**Ответ:**
HTTP/1.1 200 OK

date: Wed, 16 Dec 2026 16:36:50 GMT

server: uvicorn

content-type: application/json

content-length: 135

{"jsonrpc":"2.0","id":5,"result":{"content":[{"text":"Б-204","type":"text"}],"isError":false,"structuredContent":{"result":"Б-204"}}}%

**ORBIT:**

curl -i http://127.0.0.1:8000/mcp \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json, text/event-stream' \
  --data '{"jsonrpc":"2.0","id":6,"method":"tools/call","params":{"name":"lookup_club_room","arguments":{"club_id":"ORBIT"}}}'

**Ответ:**

HTTP/1.1 200 OK

date: Wed, 16 Dec 2026 16:37:01 GMT

server: uvicorn

content-type: application/json

content-length: 175

{"jsonrpc":"2.0","id":6,"result":{"content":[{"text":"Клуб не найден","type":"text"}],"isError":false,"structuredContent":{"result":"Клуб не найден"}}}%

## 8. Контейнер на ВМ

- Мои команды сборки и запуска:

**Сборка**

artem@MacBook-Air-Artem starter % docker build -t club-mcp .
[+] Building 0.9s (10/10) FINISHED                                                                                 docker:desktop-linux
 => [internal] load build definition from Dockerfile                                                                               0.0s
 => => transferring dockerfile: 630B                                                                                               0.0s
 => [internal] load metadata for docker.io/library/python:3.14-slim                                                                0.8s
 => [internal] load .dockerignore                                                                                                  0.0s
 => => transferring context: 108B                                                                                                  0.0s
 => [1/5] FROM docker.io/library/python:3.14-slim@sha256:03d49e06b761277805c529646a538515c22d7b1e2240fc62b704b0e027a2ae2e          0.0s
 => => resolve docker.io/library/python:3.14-slim@sha256:03d49e06b761277805c529646a538515c22d7b1e2240fc62b704b0e027a2ae2e          0.0s
 => [internal] load build context                                                                                                  0.0s
 => => transferring context: 128B                                                                                                  0.0s
 => CACHED [2/5] WORKDIR /app                                                                                                      0.0s
 => CACHED [3/5] COPY requirements.txt .                                                                                           0.0s
 => CACHED [4/5] RUN pip install --no-cache-dir -r requirements.txt                                                                0.0s
 => CACHED [5/5] COPY server.py tools.py schedule.json ./                                                                          0.0s
 => exporting to image                                                                                                             0.0s
 => => exporting layers                                                                                                            0.0s
 => => exporting manifest sha256:9bd38fe0286612c79dc7c9be36ed97c99e9e9709db656e5f34eb7ff687fc20e5                                  0.0s
 => => exporting config sha256:169a6d7d5e8f9afd05e43ffa8c322ee14e5cd85dab43eb10e116e48ec379a31e                                    0.0s
 => => exporting attestation manifest sha256:23978f0c1612948ccf67c38ec22055b91ae9bf48de69b6c846e308cbc00fdfce                      0.0s
 => => exporting manifest list sha256:e3d675173ac5c16e6232baf859ef1ebc4f79c58b1f2c8858abbb657be4789d0a                             0.0s
 => => naming to docker.io/library/club-mcp:latest                                                                                 0.0s
 => => unpacking to docker.io/library/club-mcp:latest                                                                              0.0s

**Запуск**

artem@MacBook-Air-Artem starter % docker run -d --name club-mcp -p 127.0.0.1:8000:8000 club-mcp
200b0035ca0f41e08bc35071fbde46f9dc5583841ab01b3193203baabfccfed1
artem@MacBook-Air-Artem starter % docker ps
CONTAINER ID   IMAGE      COMMAND                  CREATED         STATUS         PORTS                      NAMES
200b0035ca0f   club-mcp   "python server.py --…"   4 seconds ago   Up 3 seconds   127.0.0.1:8000->8000/tcp   club-mcp
- Вывод одного сеанса на ВМ: `docker ps`, список инструментов и вызов поиска с результатом:

**Сборка и запуск:**

student@compute-vm-2-2-10-hdd-1797441412146:~/starter$ sudo docker build -t club-mcp .
DEPRECATED: The legacy builder is deprecated and will be removed in a future release.
            Install the buildx component to build images with BuildKit:
            https://docs.docker.com/go/buildx/

Sending build context to Docker daemon  13.82kB
Step 1/6 : FROM python:3.14-slim
3.14-slim: Pulling from library/python
7e02df976815: Pulling fs layer
fbad06553ea4: Pulling fs layer
40748add9f4f: Pulling fs layer
a5a6967a7392: Pulling fs layer
7e02df976815: Download complete
89bf8d924ce7: Download complete
40748add9f4f: Download complete
fbad06553ea4: Download complete
374fab6718d5: Download complete
a5a6967a7392: Download complete
40748add9f4f: Pull complete
fbad06553ea4: Pull complete
a5a6967a7392: Pull complete
7e02df976815: Pull complete
Digest: sha256:03d49e06b761277805c529646a538515c22d7b1e2240fc62b704b0e027a2ae2e
Status: Downloaded newer image for python:3.14-slim
 ---> 03d49e06b761
Step 2/6 : WORKDIR /app
 ---> Running in f569e6d36ba8
 ---> Removed intermediate container f569e6d36ba8
 ---> 08af97da08e7
Step 3/6 : COPY requirements.txt .
 ---> ef6355255587
Step 4/6 : RUN pip install --no-cache-dir -r requirements.txt
 ---> Running in 0c39ad25e3d5
Collecting annotated-types==0.8.0 (from -r requirements.txt (line 1))
  Downloading annotated_types-0.8.0-py3-none-any.whl.metadata (15 kB)
Collecting anyio==4.15.1 (from -r requirements.txt (line 2))
  Downloading anyio-4.15.1-py3-none-any.whl.metadata (4.7 kB)
Collecting attrs==26.1.0 (from -r requirements.txt (line 3))
  Downloading attrs-26.1.0-py3-none-any.whl.metadata (8.8 kB)
Collecting cffi==2.1.1 (from -r requirements.txt (line 4))
  Downloading cffi-2.1.1-cp314-cp314-manylinux2014_x86_64.manylinux_2_17_x86_64.whl.metadata (2.5 kB)
Collecting click==8.5.0 (from -r requirements.txt (line 5))
  Downloading click-8.5.0-py3-none-any.whl.metadata (2.6 kB)
Collecting cryptography==50.0.2 (from -r requirements.txt (line 6))
  Downloading cryptography-50.0.2-cp311-abi3-manylinux_2_34_x86_64.whl.metadata (4.4 kB)
Collecting h11==0.16.0 (from -r requirements.txt (line 7))
  Downloading h11-0.16.0-py3-none-any.whl.metadata (8.3 kB)
Collecting httpcore2==2.13.1 (from -r requirements.txt (line 8))
  Downloading httpcore2-2.13.1-py3-none-any.whl.metadata (26 kB)
Collecting httpx2==2.13.1 (from -r requirements.txt (line 9))
  Downloading httpx2-2.13.1-py3-none-any.whl.metadata (9.8 kB)
Collecting idna==3.20 (from -r requirements.txt (line 10))
  Downloading idna-3.20-py3-none-any.whl.metadata (7.2 kB)
Collecting jsonschema==4.26.0 (from -r requirements.txt (line 11))
  Downloading jsonschema-4.26.0-py3-none-any.whl.metadata (7.6 kB)
Collecting jsonschema-specifications==2025.9.1 (from -r requirements.txt (line 12))
  Downloading jsonschema_specifications-2025.9.1-py3-none-any.whl.metadata (2.9 kB)
Collecting mcp==2.3.0 (from -r requirements.txt (line 13))
  Downloading mcp-2.3.0-py3-none-any.whl.metadata (6.6 kB)
Collecting mcp-types==2.3.0 (from -r requirements.txt (line 14))
  Downloading mcp_types-2.3.0-py3-none-any.whl.metadata (1.9 kB)
Collecting opentelemetry-api==1.45.0 (from -r requirements.txt (line 15))
  Downloading opentelemetry_api-1.45.0-py3-none-any.whl.metadata (1.4 kB)
Collecting pycparser==3.0 (from -r requirements.txt (line 16))
  Downloading pycparser-3.0-py3-none-any.whl.metadata (8.2 kB)
Collecting pydantic==2.13.5 (from -r requirements.txt (line 17))
  Downloading pydantic-2.13.5-py3-none-any.whl.metadata (110 kB)
Collecting pydantic_core==2.46.5 (from -r requirements.txt (line 18))
  Downloading pydantic_core-2.46.5-cp314-cp314-manylinux_2_17_x86_64.manylinux2014_x86_64.whl.metadata (6.6 kB)
Collecting PyJWT==2.15.1 (from -r requirements.txt (line 19))
  Downloading pyjwt-2.15.1-py3-none-any.whl.metadata (3.5 kB)
Collecting python-multipart==0.0.32 (from -r requirements.txt (line 20))
  Downloading python_multipart-0.0.32-py3-none-any.whl.metadata (2.1 kB)
Collecting referencing==0.37.0 (from -r requirements.txt (line 21))
  Downloading referencing-0.37.0-py3-none-any.whl.metadata (2.8 kB)
Collecting rpds-py==2026.9.1 (from -r requirements.txt (line 22))
  Downloading rpds_py-2026.9.1-cp314-cp314-manylinux_2_17_x86_64.manylinux2014_x86_64.whl.metadata (4.1 kB)
Collecting sse-starlette==3.5.0 (from -r requirements.txt (line 23))
  Downloading sse_starlette-3.5.0-py3-none-any.whl.metadata (15 kB)
Collecting starlette==1.7.0 (from -r requirements.txt (line 24))
  Downloading starlette-1.7.0-py3-none-any.whl.metadata (6.6 kB)
Collecting truststore==0.10.4 (from -r requirements.txt (line 25))
  Downloading truststore-0.10.4-py3-none-any.whl.metadata (4.4 kB)
Collecting typing-inspection==0.4.4 (from -r requirements.txt (line 26))
  Downloading typing_inspection-0.4.4-py3-none-any.whl.metadata (2.6 kB)
Collecting typing_extensions==4.16.0 (from -r requirements.txt (line 27))
  Downloading typing_extensions-4.16.0-py3-none-any.whl.metadata (3.3 kB)
Collecting uvicorn==0.54.0 (from -r requirements.txt (line 28))
  Downloading uvicorn-0.54.0-py3-none-any.whl.metadata (6.6 kB)
Downloading annotated_types-0.8.0-py3-none-any.whl (13 kB)
Downloading anyio-4.15.1-py3-none-any.whl (132 kB)
Downloading attrs-26.1.0-py3-none-any.whl (67 kB)
Downloading cffi-2.1.1-cp314-cp314-manylinux2014_x86_64.manylinux_2_17_x86_64.whl (221 kB)
Downloading click-8.5.0-py3-none-any.whl (125 kB)
Downloading cryptography-50.0.2-cp311-abi3-manylinux_2_34_x86_64.whl (4.8 MB)
   ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━ 4.8/4.8 MB 262.5 kB/s  0:00:18
Downloading h11-0.16.0-py3-none-any.whl (37 kB)
Downloading httpcore2-2.13.1-py3-none-any.whl (83 kB)
Downloading httpx2-2.13.1-py3-none-any.whl (95 kB)
Downloading idna-3.20-py3-none-any.whl (69 kB)
Downloading jsonschema-4.26.0-py3-none-any.whl (90 kB)
Downloading jsonschema_specifications-2025.9.1-py3-none-any.whl (18 kB)
Downloading mcp-2.3.0-py3-none-any.whl (368 kB)
Downloading mcp_types-2.3.0-py3-none-any.whl (69 kB)
Downloading opentelemetry_api-1.45.0-py3-none-any.whl (60 kB)
Downloading pycparser-3.0-py3-none-any.whl (48 kB)
Downloading pydantic-2.13.5-py3-none-any.whl (472 kB)
Downloading pydantic_core-2.46.5-cp314-cp314-manylinux_2_17_x86_64.manylinux2014_x86_64.whl (2.1 MB)
   ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━ 2.1/2.1 MB 247.5 kB/s  0:00:08
Downloading pyjwt-2.15.1-py3-none-any.whl (33 kB)
Downloading python_multipart-0.0.32-py3-none-any.whl (30 kB)
Downloading referencing-0.37.0-py3-none-any.whl (26 kB)
Downloading rpds_py-2026.9.1-cp314-cp314-manylinux_2_17_x86_64.manylinux2014_x86_64.whl (371 kB)
Downloading sse_starlette-3.5.0-py3-none-any.whl (17 kB)
Downloading starlette-1.7.0-py3-none-any.whl (78 kB)
Downloading truststore-0.10.4-py3-none-any.whl (18 kB)
Downloading typing_inspection-0.4.4-py3-none-any.whl (14 kB)
Downloading typing_extensions-4.16.0-py3-none-any.whl (45 kB)
Downloading uvicorn-0.54.0-py3-none-any.whl (87 kB)
Installing collected packages: typing_extensions, truststore, rpds-py, python-multipart, PyJWT, pycparser, idna, h11, click, attrs, annotated-types, uvicorn, typing-inspection, referencing, pydantic_core, opentelemetry-api, httpcore2, cffi, anyio, starlette, pydantic, jsonschema-specifications, httpx2, cryptography, sse-starlette, mcp-types, jsonschema, mcp

Successfully installed PyJWT-2.15.1 annotated-types-0.8.0 anyio-4.15.1 attrs-26.1.0 cffi-2.1.1 click-8.5.0 cryptography-50.0.2 h11-0.16.0 httpcore2-2.13.1 httpx2-2.13.1 idna-3.20 jsonschema-4.26.0 jsonschema-specifications-2025.9.1 mcp-2.3.0 mcp-types-2.3.0 opentelemetry-api-1.45.0 pycparser-3.0 pydantic-2.13.5 pydantic_core-2.46.5 python-multipart-0.0.32 referencing-0.37.0 rpds-py-2026.9.1 sse-starlette-3.5.0 starlette-1.7.0 truststore-0.10.4 typing-inspection-0.4.4 typing_extensions-4.16.0 uvicorn-0.54.0
WARNING: Running pip as the 'root' user can result in broken permissions and conflicting behaviour with the system package manager, possibly rendering your system unusable. It is recommended to use a virtual environment instead: https://pip.pypa.io/warnings/venv. Use the --root-user-action option if you know what you are doing and want to suppress this warning.

[notice] A new release of pip is available: 26.3 -> 26.3.1
[notice] To update, run: pip install --upgrade pip
 ---> Removed intermediate container 0c39ad25e3d5
 ---> d0be234ff681
Step 5/6 : COPY server.py tools.py schedule.json ./
 ---> ef0312bba628
Step 6/6 : CMD ["python", "server.py", "--host", "0.0.0.0", "--port", "8000"]
 ---> Running in 8121da6a0bec
 ---> Removed intermediate container 8121da6a0bec
 ---> 36a435aaa9e1
Successfully built 36a435aaa9e1
Successfully tagged club-mcp:latest

student@compute-vm-2-2-10-hdd-1797441412146:~/starter$ sudo docker run -d --name club-mcp -p 127.0.0.1:8000:8000 club-mcp

0e64f5f09efb972e9d3e1b42a58d6a460ab8bf29dfe41762e03e0bb7ded934f0

student@compute-vm-2-2-10-hdd-1797441412146:~/starter$ sudo docker ps

CONTAINER ID   IMAGE      COMMAND                  CREATED         STATUS         PORTS                      NAMES
0e64f5f09efb   club-mcp   "python server.py --…"   5 seconds ago   Up 4 seconds   127.0.0.1:8000->8000/tcp   club-mcp

**Список инструментов и вызов поиска:**

student@compute-vm-2-2-10-hdd-1797441412146:~/starter$ curl -i http://127.0.0.1:8000/mcp \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json, text/event-stream' \
  --data '{"jsonrpc":"2.0","id":7,"method":"tools/list","params":{}}'
HTTP/1.1 200 OK
date: Wed, 16 Dec 2026 17:39:34 GMT
server: uvicorn
content-type: application/json
content-length: 767

{"jsonrpc":"2.0","id":7,"result":{"tools":[{"description":"Проверить связь с сервером","inputSchema":{"properties":{},"type":"object","title":"pingArguments"},"name":"ping","outputSchema":{"properties":{"result":{"title":"Result","type":"string"}},"required":["result"],"type":"object","title":"pingOutput"}},{"description":"Найти аудиторию клуба по точному идентификатору","inputSchema":{"properties":{"club_id":{"title":"Club Id","type":"string"}},"required":["club_id"],"type":"object","title":"lookup_club_roomArguments"},"name":"lookup_club_room","outputSchema":{"properties":{"result":{"title":"Result","type":"string"}},"required":["result"],"type":"object","title":"lookup_club_roomOutput"}}]}}

student@compute-vm-2-2-10-hdd-1797441412146:~/starter$ curl -i http://127.0.0.1:8000/mcp \             curl -i http://127.0.0.1:8000/mcp \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json, text/event-stream' \
  --data '{"jsonrpc":"2.0","id":8,"method":"tools/call","params":{"name":"lookup_club_room","arguments":{"club_id":"orbit"}}}'
HTTP/1.1 200 OK
date: Wed, 16 Dec 2026 17:39:44 GMT
server: uvicorn
content-type: application/json
content-length: 135

{"jsonrpc":"2.0","id":8,"result":{"content":[{"text":"Б-204","type":"text"}],"isError":false,"structuredContent":{"result":"Б-204"}}}student@compute-vm-2-2-10-hdd-1797441412146:~/starter$ 
## 10. Вопрос ассистенту

- Название клиента и способ подключения к серверу на ВМ (без секретов):
**VS Code, Copilot Agent; MCP-сервер `club-rooms` подключён по HTTP через SSH-туннель к ВМ.**
- Запись диалога или скриншоты: вопрос, имя вызванного инструмента, аргументы, результат, итоговый ответ:

![s1](screenshots/01.png)
![s2](screenshots/02.png)
![s3](screenshots/03.png)
![s4](screenshots/04.png)