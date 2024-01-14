# Создание gRPC Python проекта 
Данный документ описывает создание базового проекта gRPC на **Python**

## Работа с proto файлами текущего проекта
Подразумевается работа микросервиса в роли gRPC сервера
### Шаблон proto файла
Если proto файлы уже есть, можно пропустить этот раздел.

<details><summary>Пример proto файла</summary>

```proto
/*
В данном примере не рассматривается функционал stream
*/

syntax = "proto3";

//Название микросервиса
package sample;


/* 
Импорт сообщений с базовыми типами:
- google.protobuf.DoubleValue
- google.protobuf.FloatValue
- google.protobuf.Int64Value
- google.protobuf.UInt64Value
- google.protobuf.Int32Value
- google.protobuf.UInt32Value
- google.protobuf.BoolValue
- google.protobuf.StringValue
- google.protobuf.BytesValue
*/
import "google/protobuf/wrappers.proto";
//Импорт сообщения без содержимого 'google.protobuf.Empty'
import "google/protobuf/empty.proto";
//Импорт сообщения 'google.protobuf.Timestamp'
import "google/protobuf/timestamp.proto";

service Sample {
    // Метод не получает входных значений и возвращает timestamp
    rpc get_timestamp(google.protobuf.Empty) returns (google.protobuf.Timestamp);

    // Метод получает входное значение string и возвращает True или False
    rpc is_name_valid(google.protobuf.StringValue) returns (google.protobuf.BoolValue);

    // Метод получает входное значение string и возвращает кастомное сообщение GetDatas
    rpc get_datas(google.protobuf.StringValue) returns (GetDatas);
}

//Кастомное сообщение с набором данных
message Data {
    // 1,2,3 - порядковые номера свойства, должны быть уникальными
    string text = 1;
    // int32 - представляет целочисленное знаковое число без точки размером 32 бита (4 байта)
    int32 score = 2;
}

message GetDatas {
    //Массив данных типа Data
    repeated Data datas = 1; 
}

```
</details>

### Создание proto файла проекта
В нашей практике мы создаём в <code>git</code> отдельную ветку <code>protos</code> с протофайлами который добаляем в главную ветку через функционал <code>git submodules</code>

Инициализируем <code>git</code> и сразу перейдём в ветку <code>protos</code>
```sh
git init && git checkout -b protos
```
После этого добавим <code>.gitignore</code> файл, игнорирующий все файлы, кроме файлов с расширением <code>.proto</code> и <code>README.md</code>
```sh
cat <<EOT >> .gitignore
*
!.gitignore
![Rr]eadme.md
!README.md
!*.proto
EOT
```

Добавляем proto файл с названием микросервиса и заполняем его. 

```proto
syntax = "proto3";

package sample;

import "google/protobuf/wrappers.proto";

service Sample {
    rpc get_sample(SampleRequest) returns (google.protobuf.StringValue);
}

message SampleRequest {
    string name = 1;
    optional int32 id = 2;
}
```

После этого коммитим изменения и переходим на ветку <code>main</code>
```sh
git add --all && git commit -m 'Initial microservice protos commit' && git checkout -b main
```

### Подключение ветки protos в качестве submodule
Для подключения submodule необходимо загрузить репозиторий на github

После этого выполните следующие команды, чтобы добавить submodule
```sh
git submodule add -b protos --name self-protos [GITHUB_URL] protos/self-protos
```
- <code>-b protos</code> - ветка, из которой будет загружен submodule.
- <code>--name self-protos</code> - название submodule
- <code>protos/self-protos</code> папка, в которую будет загружен submodule

Создайте коммит
```sh
git add --all && git commit -m 'Added submodule with protobuf'
```

## Настройка окружения

Добавьте <code>.gitignore</code> файл для Python
```sh
curl -o .gitignore https://raw.githubusercontent.com/github/gitignore/main/Python.gitignore
```

(Рекомендуется) Добавить и перейти в виртуальное окружение
```sh
python3 -m venv .venv && source .venv/bin/activate
```

Добавить в проект файл <code>requirements.txt</code> с минимальным набором модулей для работы с grpc
```
grpcio
protobuf
```
Установить модули, необходимые для работы и автоматической генерации кода gRPC 
```sh
pip3 install -r requirements.txt grpcio-tools
```

## Генерация кода gRPC
### Из командной строки

Создать директорию для генерируемого кода
```sh
mkdir -p ./gen/protos
```
Сгенерировать код 
```sh
python -m grpc_tools.protoc  --python_out=./gen/protos --pyi_out=./gen/protos --grpc_python_out=./gen/protos -I ./protos/self-protos ./protos/self-protos/*.proto
```
### С помощью VSCode Task
Создайте файл <code>.vscode/tasks.json</code>
<details><summary>Содержимое <code>tasks.json</code></summary>

```json
{
    "version": "2.0.0",
    "tasks": [
        {
            "label": "build",
            "type": "shell",
            "group": {
                "kind": "build",
                "isDefault": true
            },
            "dependsOn": [
                "GRPC-Tools - Self"
            ],
        },
        {
            "label": "GRPC-Tools - Self",
            "type": "shell",
            "command": "${command:python.interpreterPath}",
            "args": [
                "-m",
                "grpc_tools.protoc",
                "-I",
                "./protos/self-protos",
                "--python_out=./gen/protos",
                "--pyi_out=./gen/protos",
                "--grpc_python_out=./gen/protos",
                "./protos/self-protos/*.proto"
            ]
        }
    ]
}
```
</details>

После этого вы сможете сгенерировать код на основе proto файлов с помощью сочетания клавищ <code>cmd/ctrl + shift + B</code> либо через вкладку <code>Terminal => Run Task... => GRPC-Tools - Self/code>

<mark>ВАЖНО</mark>: необходимо создать файл <code>.env</code> с переменными среды, в который нужно добавить строку 
```
PYTHONPATH = ./gen/protos/
```
иначе сгенерированный gRPC-tools код будет выдавать ошибку

## Создание логики микросервиса на основе сгенерированного кода

### Создание класса микросервиса

В нашем проекте создадим файл <code>sample_service.py</code>
```py
from grpc import ServicerContext, StatusCode
from google.protobuf.wrappers_pb2 import StringValue
from gen.protos.sample_pb2_grpc import SampleServicer
from gen.protos.sample_pb2 import SampleRequest

class SampleService(SampleServicer):
    async def get_sample(self, request:SampleRequest, context:ServicerContext) -> StringValue|None:
        if request.id and request.id < 0:
            context.set_code(StatusCode.INVALID_ARGUMENT)
            context.set_details('id value cannot be less than zero')
            return None
        return StringValue(value=f'Hello, {request.name}!')
```

Необходимо создать класс <code>SampleService</code>, наследуемый от сгенерированного <code>SampleServicer</code> и реализовать все методы родительского класса, в нашем случает <code>get_sample</code>. Если необходимо вернуть ошибку, используются методы <code>context.setcode(StatusCode)</code> с подходящим кодом ошибки и <code>context.set_details(str)</code> с детальным описанием ошибки.

### Создание и запуск gRPC сервера

В нашем проекте создадим файл <code>main.py</code>
```py
import asyncio
import logging
from concurrent import futures
import grpc
from gen.protos.sample_pb2_grpc import add_SampleServicer_to_server
from sample_service import SampleService

logger = logging.getLogger(__name__)

async def service(port:str):
    '''Функция, обеспечивающая работу сервиса'''
    server = grpc.aio.server(futures.ThreadPoolExecutor(max_workers=10))
    add_SampleServicer_to_server(SampleService(), server)

    server.add_insecure_port(f"[::]:{port}")
    logger.info("Starting GRPC server at [::]:%s", str(port))
    await server.start()
    await server.wait_for_termination()

if __name__ == "__main__":
    grpc_port = '50051'
    loop = asyncio.get_event_loop()
    task = loop.create_task(service(grpc_port))
    loop.run_until_complete(task)
```

# Подключение к другому gRPC серверу в качестве клиента
Для работы с gRPC сервером в качестве клиента необходимо наличие proto файлов сервера. Для следующего примера мы используем <code>sample2.proto</code>, содержание которого полностью повторяем содержание <code>sample.proto</code>, за исключением <code>package sample2;</code>

## Proto файлы сервера
Их получение аналогично получению собственных proto файлов

```sh
git submodule add -b protos --name sample2-protos [GITHUB_URL] protos/sample2-protos
```
- <code>-b protos</code> - ветка, из которой будет загружен submodule.
- <code>--name sample2-protos</code> - название submodule
- <code>protos/sample2-protos</code> папка, в которую будет загружен submodule

### Генерация кода из терминала

```sh
python -m grpc_tools.protoc  --python_out=./gen/protos --pyi_out=./gen/protos --grpc_python_out=./gen/protos -I ./protos/sample2-protos ./protos/sample2-protos/*.proto
```

### Генерация кода с помощью VSCode Task

Изменим файл <code>.vscode/tasks.json</code> следующим образом:

<details><summary>Содержимое <code>tasks.json</code></summary>

```json
{
    "version": "2.0.0",
    "tasks": [
        {
            "label": "build",
            "type": "shell",
            "group": {
                "kind": "build",
                "isDefault": true
            },
            "dependsOn": [
                "GRPC-Tools - Self",
                "GRPC-Tools - Sample2"
            ],
        },
        {
            "label": "GRPC-Tools - Self",
            "type": "shell",
            "command": "${command:python.interpreterPath}",
            "args": [
                "-m",
                "grpc_tools.protoc",
                "-I",
                "./protos/self-protos",
                "--python_out=./gen/protos",
                "--pyi_out=./gen/protos",
                "--grpc_python_out=./gen/protos",
                "./protos/self-protos/*.proto"
            ]
        },
        {
            "label": "GRPC-Tools - Sample2",
            "type": "shell",
            "command": "${command:python.interpreterPath}",
            "args": [
                "-m",
                "grpc_tools.protoc",
                "-I",
                "./protos/sample2-protos",
                "--python_out=./gen/protos",
                "--pyi_out=./gen/protos",
                "--grpc_python_out=./gen/protos",
                "./protos/sample2-protos/*.proto"
            ]
        }
    ]
}
```
</details>

Была добавлена новая задача <code>GRPC-Tools - Sample2</code>, которая генерирует код на основе полученных proto файлов. Кроме того, был изменён dependsOn:
```yaml
"dependsOn": [
                "GRPC-Tools - Self",
                "GRPC-Tools - Sample2"
            ],
```
Таким образом, при нажатии комбинации <code>cmd/ctrl + shift + B</code> будет сгенерирован код для всех proto файлов в проекте.

## Создание класса клиента
Создадим файл <code>sample2_client.py</code>
```py
import logging
import grpc
from google.protobuf.wrappers_pb2 import StringValue
from gen.protos.sample2_pb2_grpc import Sample2Stub
from gen.protos.sample2_pb2 import Sample2Request

logger = logging.getLogger(__name__)

class Sample2Client:
    def __init__(self, end_point: str):
        self.end_point = end_point

    async def get_sample(self, name:str, sample_id:int|None) -> str|None:
        try:
            async with grpc.aio.insecure_channel(self.end_point) as channel:
                stub = Sample2Stub(channel)
                request = Sample2Request(name=name, id=sample_id)
                result:StringValue = await stub.get_sample(request)
                return result.value
        except grpc.RpcError as error:
            logger.error('(CODE %s) %s',error.code(), error.details()) # type: ignore
            raise error

__end_point = '127.0.0.1:50052'
sample2_client = Sample2Client(__end_point)
```

## Применение клиента
Изменим <code>sample_service.py</code>, чтобы  <code>sample_service</code> мог использовать созданный класс gRPC клиента

```py
import logging
from grpc import ServicerContext, StatusCode, RpcError
from google.protobuf.wrappers_pb2 import StringValue
from gen.protos.sample_pb2_grpc import SampleServicer
from gen.protos.sample_pb2 import SampleRequest
from sample2_client import sample2_client

logger = logging.getLogger(__name__)

class SampleService(SampleServicer):
    async def get_sample(self, request:SampleRequest, context:ServicerContext) -> StringValue:
        if request.id and request.id < 0:
            context.set_code(StatusCode.INVALID_ARGUMENT)
            context.set_details('id value cannot be less than zero')
            return StringValue()
        try:
            result:str = await sample2_client.get_sample(request.name, request.id)
            return StringValue(value=result)
        except RpcError as error:
            code = error.code() # type: ignore
            details = error.details() # type: ignore
            logger.error('(CODE %s) %s', code, details) # type: ignore
            return StringValue()
```