# Dependency Hell

**Многоязычный инструмент для анализа транзитивных зависимостей npm-пакетов.**

Dependency Hell получает метаданные пакета из npm-реестра или тестового JSON, строит направленный граф, обнаруживает циклы и рассчитывает допустимый порядок зависимостей. Результаты сохраняются в PostgreSQL и доступны через REST API и консольный интерфейс.

Проект создан как учебный эксперимент с микросервисной архитектурой и семью языками программирования: Python, Java, Kotlin, Go, Rust, C# и JavaScript.

## Быстрый старт

### Требования

- **Python 3** — запуск CLI на компьютере.
- **Docker Desktop** с Docker Compose — сборка и запуск сервисов и PostgreSQL.
- Доступ к сети — для первой загрузки Docker-образов и анализа настоящих npm-пакетов.

Отдельно устанавливать Java, Kotlin, Go, Rust, C# или Node.js для обычного запуска не требуется: они используются внутри Docker-образов. Для локального сравнения с `npm ls` понадобятся Node.js и npm на компьютере.

### Сборка и запуск

Клонируйте репозиторий или перейдите в уже существующую папку проекта:

```bash
git clone https://github.com/S1notik/dependency-hell.git
cd dependency-hell
```

Запустите Docker Desktop, затем соберите образы и поднимите сервисы:

```bash
docker compose up --build -d
docker compose ps
```

При первой сборке Docker скачивает базовые образы и зависимости. На следующих запусках можно использовать `docker compose up -d`; после изменения кода используйте `--build`, чтобы обновить образы и контейнеры. Дождитесь состояния `healthy` у сервисов с проверкой готовности и запуска `api`.

Чтобы только собрать образы без запуска контейнеров:

```bash
docker compose build
```

Для запуска обновлённых контейнеров после отдельной сборки выполните `docker compose up -d`.

Проверить, что Spring Boot отвечает:

```bash
curl http://127.0.0.1:8080/api/health
```

Ожидаемый ответ:

```json
{"status":"UP"}
```

Эта проверка показывает доступность API, но отдельно не проверяет доступ к npm-реестру и все остальные сервисы.

### Первый анализ

Постройте граф для локального тестового примера — доступ к npm для него не нужен:

```bash
python3 python/hell.py --graph examples/test/config.csv
```

Ожидаемый результат:

```text
Корень: A
Порядок DFS: A -> B -> C
Вершин: 3; связей: 3
Связи:
  A -> B
  B -> C
  A -> C
run_id=<UUID запуска>
```

Проверьте порядок зависимостей и текст графа:

```bash
python3 python/hell.py --order examples/test/config.csv
python3 python/hell.py examples/test/config.csv
```

Первая команда выводит порядок `C → B → A`. Вторая выводит текст Mermaid и, поскольку в этом примере `ascii_tree=true`, ASCII-дерево; затем создаёт SVG и открывает его в браузере по умолчанию. Путь к файлу отображается в терминале. Каждая команда создаёт отдельный запуск со своим `run_id`.

Для настоящего npm-пакета:

```bash
python3 python/hell.py --graph examples/npm-small.csv
```

Этот пример анализирует `is-even` и требует доступности npm-реестра из контейнера Go. Версии и состав зависимостей зависят от метаданных реестра.

Примеры изображений трёх реальных пакетов (при повторном запуске укажите новые имена файлов):

```bash
python3 python/hell.py examples/npm-small.csv --svg is-even.svg
python3 python/hell.py examples/npm-is-odd.csv --svg is-odd.svg
python3 python/hell.py examples/npm-is-number.csv --svg is-number.svg
```

В тестовом режиме граф можно проверить без сети:

```bash
python3 python/hell.py examples/test-diamond/config.csv
python3 python/hell.py examples/test-cycle/config.csv
python3 python/hell.py examples/test-self/config.csv
```

Остановка сервисов с сохранением данных в Docker volume:

```bash
docker compose down
```

## Содержание

- [Интерфейс командной строки](#интерфейс-командной-строки)
- [Конфигурация и примеры](#конфигурация-и-примеры)
- [Архитектура](#архитектура)
- [REST API](#rest-api)
- [Ключевые классы и функции](#ключевые-классы-и-функции)
- [Данные и миграции](#данные-и-миграции)
- [Схемы базы данных](#схемы-базы-данных)
- [Тесты и сравнение с npm](#тесты-и-сравнение-с-npm)
- [Ограничения и диагностика](#ограничения-и-диагностика)

## Интерфейс командной строки

```bash
python3 python/hell.py [флаг] [путь-к-CSV]
```

Если путь не указан, используется `config.csv` из текущей рабочей директории. В корне репозитория он настроен на пакет `express`.

| Режим | Назначение | Пример |
|---|---|---|
| `--local` | Проверить настройки локально, без API и базы | `python3 python/hell.py --local examples/test/config.csv` |
| `--direct` | Получить прямые зависимости реального npm-пакета | `python3 python/hell.py --direct examples/npm-small.csv` |
| `--graph` | Построить граф и вывести рёбра и порядок DFS | `python3 python/hell.py --graph examples/test/config.csv` |
| `--order` | Построить граф и рассчитать порядок зависимостей | `python3 python/hell.py --order examples/test/config.csv` |
| `--json` | Вернуть граф и порядок в JSON для обработки и сравнения | `python3 python/hell.py --json examples/test/config.csv` |
| Без флага | Вывести Mermaid, при необходимости ASCII, и открыть изображение SVG | `python3 python/hell.py examples/test/config.csv` |
| `--svg ФАЙЛ` | Сохранить SVG в указанное место | `python3 python/hell.py examples/test/config.csv --svg graph.svg` |
| `--no-open` | Создать SVG, не открывая окно автоматически | `python3 python/hell.py examples/test/config.csv --no-open` |
| `--help` | Показать справку | `python3 python/hell.py --help` |

`--local`, `--direct`, `--graph` и `--order` — взаимоисключающие режимы. `--json` можно указать отдельно или вместе с `--order`; с `--local`, `--direct` и `--graph` его совмещать нельзя. `--direct` поддерживает только npm-режим.

Режим по умолчанию формирует текст Mermaid и изображение SVG из одного графа. Python сохраняет SVG во временную папку и открывает его в браузере по умолчанию. `--svg ФАЙЛ` задаёт своё место сохранения; существующий файл не перезаписывается. `--no-open` оставляет SVG на диске, но не открывает окно — удобно для серверов и автоматических проверок. Эти два флага используются только с режимом визуализации по умолчанию.

На изображении стрелка направлена от пакета к его зависимости, а красный пунктир отмечает ребро, замыкающее цикл. SVG строится локально из данных графа без дополнительных библиотек; Mermaid по-прежнему создаётся Kotlin-компонентом. Порядок зависимостей рассчитывается отдельно через `--order` или `--json`. `--local` проверяет настройки и доступность тестового файла, но не выполняет полную проверку содержимого тестового графа.

## Конфигурация и примеры

CSV-файл в UTF-8 содержит заголовок и четыре параметра:

```csv
key,value
package,express
repository,https://registry.npmjs.org
test_mode,false
ascii_tree,true
```

| Поле | Назначение |
|---|---|
| `package` | Имя npm-пакета или имя тестовой вершины из заглавных латинских букв. |
| `repository` | HTTP(S)-адрес npm-реестра либо путь к тестовому JSON. |
| `test_mode` | `true` — локальный тестовый граф; `false` — npm-реестр. |
| `ascii_tree` | `true` — дополнительно формировать ASCII-дерево; `false` — не выводить ASCII. Mermaid и SVG доступны в обоих случаях. |

Относительный путь `repository` в тестовом режиме считается от папки CSV-файла. Пример тестового графа:

```json
{
  "A": ["B", "C"],
  "B": ["C"],
  "C": []
}
```

| Конфигурация | Сценарий | Ожидаемая особенность |
|---|---|---|
| [`examples/test/config.csv`](examples/test/config.csv) | Обычный граф | DFS: `A, B, C`; порядок: `C, B, A`. |
| [`examples/test-diamond/config.csv`](examples/test-diamond/config.csv) | Общая зависимость | `D` используется двумя пакетами, но цикла нет. |
| [`examples/test-cycle/config.csv`](examples/test-cycle/config.csv) | Цикл `A → B → C → A` | Строгий порядок невозможен. |
| [`examples/test-self/config.csv`](examples/test-self/config.csv) | Самопетля `A → A` | Связь отмечается как цикл. |
| [`examples/npm-small.csv`](examples/npm-small.csv) | Реестр npm | Пакет `is-even`. |
| [`examples/npm-is-odd.csv`](examples/npm-is-odd.csv) | Реестр npm | Пакет `is-odd`. |
| [`examples/npm-is-number.csv`](examples/npm-is-number.csv) | Реестр npm | Пакет `is-number`. |

Обозначение `A → B` означает «A зависит от B». Поэтому в рассчитанном порядке `B` должно находиться раньше `A`. Порядок DFS описывает посещение вершин и не является фактической хронологией скачивания npm-пакетов.

## Архитектура

```mermaid
flowchart TD
    User["Пользователь"] --> CLI["Python CLI на хосте"]

    subgraph Compose["Docker Compose"]
        API["Spring Boot: Java + Kotlin :8080"]
        Graph["Rust: graph :8082"]
        Registry["Go: registry :8081"]
        Versions["C#: versions :8083"]
        Tree["Node.js: tree :8084"]
        DB[("PostgreSQL :5432")]

        API <-->|HTTP и JSON| Graph
        API <-->|HTTP и JSON| Registry
        API <-->|HTTP и JSON| Versions
        API <-->|HTTP и JSON| Tree
        API <-->|JDBC и SQL| DB
    end

    CLI <-->|HTTP и JSON| API
    Registry <-->|HTTP и JSON| NPM["npm-реестр"]
```

Связи HTTP на схеме обозначают обмен запросами и ответами. При анализе npm Rust дополнительно вызывает внутренний маршрут Spring `/api/internal/resolve`. Kotlin-компоненты работают внутри процесса API; отдельного контейнера Kotlin нет.

### Роли компонентов

| Компонент | Технология | Ответственность |
|---|---|---|
| CLI | Python | Чтение CSV, проверка настроек, вызовы API, создание и открытие изображения SVG. |
| `api` | Java 21, Spring Boot | REST API, координация сервисов, проверка и сохранение данных. |
| API-компоненты | Kotlin | Проверка порядка и формирование текста Mermaid. |
| `registry` | Go | HTTP-запросы к npm-реестру, чтение метаданных, кеширование. |
| `versions` | C# / .NET 10 | Выбор подходящей опубликованной версии по диапазону или тегу. |
| `graph` | Rust | Нерекурсивный DFS, обнаружение циклов и расчёт порядка. |
| `tree` | JavaScript / Node.js | Построение ASCII-дерева по готовому графу. |
| `postgres` | PostgreSQL 17 | Хранение запусков и результатов; Flyway применяет миграции. |

### Поток обработки npm-пакета

1. Python проверяет CSV и создаёт запуск через Spring API.
2. Spring получает запрос на граф и вызывает Rust.
3. Rust запрашивает разрешение пакета через внутренний API Spring.
4. Spring через Go получает доступные версии и теги; C# выбирает подходящую версию; Go возвращает её зависимости.
5. Rust повторяет обход для зависимостей, формирует вершины и связи и отмечает обратные рёбра DFS.
6. Spring проверяет результат и сохраняет его в PostgreSQL.
7. По выбранному сценарию Rust рассчитывает порядок либо Kotlin формирует Mermaid и Node.js создаёт ASCII.
8. В режиме визуализации Python создаёт SVG из полученного графа и открывает файл на компьютере.

В тестовом режиме входной граф передаётся из локального JSON, без обращения к npm-реестру. Приложение получает метаданные пакетов и не устанавливает пакеты командой `npm install`.

### Сервисы и порты

Все порты из `compose.yaml` привязаны к `127.0.0.1` компьютера. Внутри сети Compose сервисы обращаются друг к другу по именам, например `http://graph:8082`.

| Сервис | Адрес на компьютере | Проверка |
|---|---|---|
| Spring Boot API | `127.0.0.1:8080` | `GET /api/health` |
| Go registry | `127.0.0.1:8081` | `GET /health` |
| Rust graph | `127.0.0.1:8082` | `GET /health` |
| C# versions | `127.0.0.1:8083` | `GET /health` |
| Node.js tree | `127.0.0.1:8084` | `GET /health` |
| PostgreSQL | `127.0.0.1:5432` | `pg_isready` внутри контейнера |

Основные переменные окружения:

| Переменная | Где используется | Значение в Compose или по умолчанию |
|---|---|---|
| `DEPENDENCY_HELL_API_URL` | Python CLI | `http://127.0.0.1:8080` |
| `DB_URL` | Spring Boot | `jdbc:postgresql://postgres:5432/dependency_hell` в Compose |
| `DB_USER`, `DB_PASSWORD` | Spring Boot | `hell`, `hell_local` в Compose |
| `REGISTRY_ADAPTER_URL` | Spring Boot | `http://registry:8081` в Compose |
| `GRAPH_SERVICE_URL` | Spring Boot | `http://graph:8082` в Compose |
| `VERSION_RESOLVER_URL` | Spring Boot | `http://versions:8083` в Compose |
| `TREE_SERVICE_URL` | Spring Boot | `http://tree:8084` в Compose |
| `SPRING_INTERNAL_URL` | Rust | `http://api:8080` в Compose |

CLI запускается на компьютере и использует адрес хоста, а значения вида `http://graph:8082` работают внутри сети контейнеров.

## REST API

Базовый адрес при локальном запуске: `http://127.0.0.1:8080`. `{id}` — идентификатор запуска, возвращённый `POST /api/runs`.

| Метод и маршрут | Назначение |
|---|---|
| `GET /api/health` | Проверить доступность Spring Boot. |
| `POST /api/runs` | Создать запуск из настроек. |
| `GET /api/runs/{id}` | Получить настройки и состояние запуска. |
| `POST /api/runs/{id}/dependencies` | Получить и сохранить прямые зависимости npm-пакета. |
| `GET /api/runs/{id}/dependencies` | Прочитать сохранённые прямые зависимости. |
| `POST /api/runs/{id}/graph` | Построить и сохранить граф. |
| `GET /api/runs/{id}/graph` | Прочитать сохранённый граф. |
| `POST /api/runs/{id}/load-order` | Рассчитать и сохранить порядок зависимостей. |
| `GET /api/runs/{id}/load-order` | Прочитать сохранённый порядок. |
| `POST /api/runs/{id}/visualization` | Сформировать и сохранить Mermaid и опциональное ASCII. |
| `GET /api/runs/{id}/visualization` | Прочитать сохранённый текст графа. |

Прямые зависимости и построение полного графа — отдельные операции. Для списка прямых зависимостей используйте `POST .../dependencies` или CLI с `--direct`.

### Пример: тестовый граф через HTTP

Создайте запуск:

```bash
curl -sS -X POST http://127.0.0.1:8080/api/runs \
  -H 'Content-Type: application/json' \
  -d '{"packageName":"A","repository":"repository.json","testMode":true,"asciiTree":true}'
```

Скопируйте поле `id` из ответа и используйте его в следующих запросах:

```bash
RUN_ID="вставьте-id-из-ответа"
```

Постройте тестовый граф. В тестовом режиме его содержимое должно быть передано в поле `testGraph`:

```bash
curl -sS -X POST "http://127.0.0.1:8080/api/runs/$RUN_ID/graph" \
  -H 'Content-Type: application/json' \
  -d '{"testGraph":{"A":["B","C"],"B":["C"],"C":[]}}'
```

При запуске через CLI Python сам читает тестовый файл и отправляет его содержимое. В npm-режиме `testGraph` не нужен и тело запроса графа может отсутствовать.

Рассчитайте порядок и получите сохранённые данные:

```bash
curl -sS -X POST "http://127.0.0.1:8080/api/runs/$RUN_ID/load-order"
curl -sS "http://127.0.0.1:8080/api/runs/$RUN_ID/graph"
curl -sS "http://127.0.0.1:8080/api/runs/$RUN_ID/load-order"
```

Результат порядка для этого примера:

```json
{
  "possible": true,
  "packages": ["C", "B", "A"],
  "cycleEdges": []
}
```

При цикле `possible` равно `false`, `packages` пуст, а `cycleEdges` содержит обратные рёбра, отмеченные обходом DFS. Это успешный результат анализа циклического графа, а не выдуманный порядок.

Для формирования текста графа используйте `POST .../visualization`. Ответ содержит `mermaid` и `asciiTree`; при выключенном ASCII значение `asciiTree` равно `null`, а Node.js-сервис не вызывается.

Повторное построение графа для того же `run_id` заменяет сохранённый граф и удаляет связанные с прежним графом порядок и визуализацию.

### Внутренние HTTP-контракты

Эти маршруты используются компонентами проекта; они также доступны на локальных портах, указанных в таблице сервисов.

| Сервис | Маршрут | Назначение |
|---|---|---|
| Spring | `POST /api/internal/resolve` | Запрос Rust на разрешение npm-пакета и диапазона. |
| Go | `POST /api/dependencies` | Прямые зависимости версии с тегом `latest`. |
| Go | `POST /api/versions` | Список версий и тегов пакета. |
| Go | `POST /api/version` | Зависимости конкретной версии. |
| Rust | `POST /api/graph` | Построение графа. |
| Rust | `POST /api/order` | Расчёт порядка по переданному графу. |
| C# | `POST /api/resolve` | Выбор версии по спецификации. |
| Node.js | `POST /api/ascii-tree` | ASCII-представление графа. |

Типичные ответы API: `200` — успешная операция, `201` — запуск создан, `400` — неверные данные, `404` — не найден маршрут или запуск, `409` — нужный результат ещё не построен, `502` — ошибка взаимодействия с другим сервисом или реестром. Точная причина приводится в ответе сервиса.

## Ключевые классы и функции

### Python CLI

| Файл / функция | Ответственность |
|---|---|
| [`python/hell.py`](python/hell.py) — `main` | Разбирает аргументы, выбирает сценарий и выводит результат. |
| `read_config`, `ValidateEVERYTHING` | Читают и проверяют CSV и значения настроек. |
| `send_config` | Отправляет конфигурацию в Spring и получает `run_id`. |
| [`python/stage2.py`](python/stage2.py) — `fetch_direct_dependencies` | Запрашивает прямые зависимости. |
| [`python/stage3.py`](python/stage3.py) — `read_test_graph`, `fetch_graph` | Читает тестовый граф и запрашивает построение. |
| [`python/stage4.py`](python/stage4.py) — `fetch_load_order` | Запрашивает и проверяет порядок. |
| [`python/stage5.py`](python/stage5.py) — `fetch_visualization` | Запрашивает и проверяет Mermaid и ASCII. |
| [`python/svg_graph.py`](python/svg_graph.py) — `graph_layout`, `render_svg` | Размещает вершины по уровням и формирует SVG со стрелками и циклами. |
| `save_svg`, `open_svg` | Сохраняют изображение и открывают его стандартной программой. |

### Java и Kotlin

| Класс / метод | Ответственность |
|---|---|
| `StageOneApplication` | Точка запуска Spring Boot. |
| `ConfigurationController`, `GraphController`, `LoadOrderController`, `VisualizationController` | Принимают HTTP-запросы и передают работу сервисам. |
| `InternalResolutionController` | Предоставляет Rust внутренний маршрут разрешения пакета. |
| `ConfigurationService.create` | Проверяет настройки и создаёт запуск. |
| `DependencyService.analyze` | Получает и сохраняет прямые зависимости через Go. |
| `GraphService.build` | Вызывает Rust, проверяет и сохраняет граф. |
| `LoadOrderService.build` | Получает порядок от Rust и проверяет его. |
| `ResolutionService.resolve` | Координирует Go и C# при выборе версии и получении её зависимостей. |
| `VisualizationService.build` | Вызывает Kotlin для Mermaid и при необходимости Node.js для ASCII. |
| `RegistryClient`, `GraphClient`, `VersionClient`, `TreeClient` | Инкапсулируют HTTP-вызовы отдельных сервисов. |
| `RunRepository`, `GraphRepository`, `LoadOrderRepository`, `VisualizationRepository` | Читают и сохраняют соответствующие данные через JDBC. |
| `ApiModels` | Содержит модели запросов и ответов: `Run`, `GraphResult`, `LoadOrder` и другие. |
| Kotlin `LoadOrderValidation.problem` | Проверяет полноту порядка и положение каждой зависимости. |
| Kotlin `MermaidRenderer.render` | Формирует текст Mermaid и экранирует подписи. |

Java обращается к Kotlin через интерфейсы `OrderValidator` и `MermaidFormatter`. Отдельные `GraphStorageService`, `LoadOrderStorageService` и `VisualizationStorageService` задают транзакционные операции сохранения.

### Go, Rust, C# и JavaScript

| Компонент / функция | Ответственность |
|---|---|
| Go `fetchDirect` | Читает `dist-tags.latest` и прямые зависимости выбранной версии. |
| Go `registryDo` | Выполняет HTTP-запрос с ограниченным повтором при тайм-ауте. |
| Go `getStage3Metadata` | Получает и временно кеширует npm-метаданные. |
| Rust `build_graph` | Обходит зависимости с явным стеком и отмечает обратные рёбра DFS. |
| Rust `calculate_load_order` | Рассчитывает порядок по графу или сообщает о цикле. |
| Rust `process`, `resolve_remote` | Выбирают тестовый или npm-режим и запрашивают разрешение пакетов у Spring. |
| C# `VersionResolver.Resolve` | Выбирает подходящую версию из опубликованных. |
| JavaScript `buildAsciiTree` | Формирует ASCII с отметками `[цикл]` и `[уже показан]`. |
| JavaScript `compare` | Сравнивает граф и порядок проекта с логическим деревом `npm ls`. |

## Данные и миграции

Flyway применяет SQL-файлы из [`database/migrations`](database/migrations) при запуске API:

| Миграция | Данные |
|---|---|
| V1 | `analysis_runs` — настройки и состояние запуска. |
| V2 | `direct_dependencies` и версия корневого пакета. |
| V3 | `graphs`, `graph_nodes`, `graph_edges`. |
| V4 | `load_orders`, `load_order_entries`. |
| V5 | `visualizations` — Mermaid и ASCII. |

Данные PostgreSQL сохраняются в именованном volume `dependency_hell_data`. Локальные имя базы, пользователь и пароль заданы в `compose.yaml`; значения `hell` / `hell_local` предназначены для учебного окружения.

Основные каталоги:

```text
python/                 CLI и функции этапов
java/code/              Spring Boot: контроллеры, сервисы, клиенты, репозитории
kotlin/                 Mermaid и проверка порядка
go/stage2/              Адаптер npm-реестра
rust/stage3/            DFS, циклы и порядок зависимостей
csharp/stage3/          Выбор версии
javascript/             ASCII-сервис и сравнение с npm
database/migrations/    Миграции Flyway
examples/               CSV-конфигурации и тестовые графы
checks/                 Тесты Python, Java и утилиты сравнения
compose.yaml            Сервисы, сеть, порты и volume
```

## Схемы базы данных

В PostgreSQL хранится информация о каждом запуске анализа и его результатах. Схемы ниже составлены по миграциям V1–V5 и разделены на две части для удобства чтения. `graphs` и `graph_nodes` повторяются на обеих схемах: это одни и те же таблицы.

### Как читать обозначения

| Обозначение | Значение |
|---|---|
| `PK` | Первичный ключ: отличает запись от остальных. Он может состоять из нескольких полей. |
| `FK` | Внешний ключ: ссылается на запись в другой таблице. Он тоже может состоять из нескольких полей. |
| `nullable` | Поле может быть пустым (`NULL`). |
| `||` | Ровно одна связанная запись. |
| `o|` | Ноль или одна связанная запись. |
| `o{` | Ноль или много связанных записей. |

Например, `analysis_runs ||--o| graphs` означает: у одного запуска может быть ноль или один граф, а каждый граф относится ровно к одному запуску. Графа ещё может не быть, если анализ не дошёл до его построения или завершился ошибкой.

### Запуски, зависимости и граф

```mermaid
erDiagram
    analysis_runs ||--o{ direct_dependencies : "прямые зависимости"
    analysis_runs ||--o| graphs : "граф запуска"
    graphs ||--o{ graph_nodes : "вершины"
    graphs ||--o{ graph_edges : "рёбра"
    graph_nodes ||--o{ graph_edges : "начало ребра"
    graph_nodes ||--o{ graph_edges : "конец ребра"

    analysis_runs {
        varchar(36) id PK
        varchar(214) package_name
        varchar(2048) repository
        boolean test_mode
        boolean ascii_tree
        varchar(32) status
        integer stage
        timestamptz created_at
        varchar(255) package_version "nullable"
    }
    direct_dependencies {
        varchar(36) run_id PK, FK
        varchar(214) name PK
        text version_spec
    }
    graphs {
        varchar(36) run_id PK, FK
        varchar(512) root_id
    }
    graph_nodes {
        varchar(36) run_id PK, FK
        varchar(512) node_id PK
        varchar(214) package_name
        varchar(255) package_version "nullable"
        integer visit_index
    }
    graph_edges {
        varchar(36) run_id PK, FK
        varchar(512) from_id PK, FK
        varchar(512) to_id PK, FK
        boolean is_cycle
        integer edge_index
    }
```

| Таблица | Что хранит |
|---|---|
| `analysis_runs` | Один запуск: его идентификатор, пакет, настройки, статус и время создания. |
| `direct_dependencies` | Непосредственные зависимости корневого пакета и ограничения их версий. |
| `graphs` | Граф запуска и идентификатор его корневой вершины. |
| `graph_nodes` | Вершины графа — пакеты; `visit_index` задаёт порядок обхода DFS. |
| `graph_edges` | Направленные связи между вершинами. `is_cycle` отмечает обратное ребро DFS, замыкающее цикл, а `edge_index` сохраняет порядок рёбер. |

Для примера, если пакет `A` зависит от `B`, в `graph_nodes` будут две вершины — `A` и `B`, а в `graph_edges` появится запись `from_id = A`, `to_id = B`. У обеих вершин и ребра будет общий `run_id`, связывающий их с одним графом и запуском.

### Порядок загрузки и визуализация

```mermaid
erDiagram
    graphs ||--o{ graph_nodes : "вершины"
    graphs ||--o| load_orders : "порядок загрузки"
    graphs ||--o| visualizations : "текст графа"
    load_orders ||--o{ load_order_entries : "позиции"
    graph_nodes ||..o| load_order_entries : "вершина в порядке"

    graphs {
        varchar(36) run_id PK, FK
        varchar(512) root_id
    }
    graph_nodes {
        varchar(36) run_id PK, FK
        varchar(512) node_id PK
        varchar(214) package_name
        varchar(255) package_version "nullable"
        integer visit_index
    }
    load_orders {
        varchar(36) run_id PK, FK
        boolean possible
    }
    load_order_entries {
        varchar(36) run_id PK, FK
        integer position PK
        varchar(512) node_id FK
    }
    visualizations {
        varchar(36) run_id PK, FK
        text mermaid
        text ascii_tree "nullable"
    }
```

| Таблица | Что хранит |
|---|---|
| `load_orders` | Результат расчёта порядка: `possible` показывает, существует ли строгий порядок загрузки. |
| `load_order_entries` | Вершины и их позиции в порядке загрузки — сначала зависимости, затем зависящие от них пакеты. |
| `visualizations` | Текст графа в формате Mermaid и, если он был сформирован, ASCII-дерево. |

У графа может пока не быть сохранённого порядка или визуализации: их наличие зависит от выполненных запросов. Если обнаружен цикл, `possible = false`, строгого порядка нет, а замыкающие цикл рёбра берутся из `graph_edges` по признаку `is_cycle = true`.

### Важные связи и ограничения

- `analysis_runs.id` и связанные с ним поля `run_id` указывают на один запуск. В таблицах `graphs`, `load_orders` и `visualizations` поле `run_id` одновременно является первичным и внешним ключом, поэтому для одного графа возможна максимум одна запись каждого вида.
- Вершина определяется парой `(run_id, node_id)`. У ребра составной первичный ключ `(run_id, from_id, to_id)`: пары `(run_id, from_id)` и `(run_id, to_id)` ссылаются на вершины **того же графа**.
- Запись порядка определяется парой `(run_id, position)`; пара `(run_id, node_id)` ссылается на вершину и уникальна в таблице порядка. Поэтому одна вершина не может повториться в порядке одного запуска.
- Для вершин также уникальна пара `(run_id, visit_index)`: позиции обхода DFS не повторяются внутри одного графа.
- `graphs.root_id` содержит идентификатор корневой вершины, но отдельный внешний ключ для него в миграциях не объявлен.
- Для ряда связей задано `ON DELETE CASCADE`: например, при удалении запуска связанный граф и данные, зависящие от него, удаляются автоматически. Для внешних ключей начала и конца ребра на отдельные вершины каскадное удаление не задано.

Схемы записаны в формате Mermaid. GitHub отображает их как диаграммы. В VS Code откройте предпросмотр `README.md` сочетанием **⌘ Shift V** на macOS или **Ctrl Shift V** на Windows/Linux. Если в старой версии VS Code диаграммы не отображаются, обновите редактор или установите расширение Markdown Preview Mermaid Support.

## Тесты и сравнение с npm

При сборке образов Dockerfile запускают Maven-тесты Java/Kotlin, Go- и Rust-тесты, самопроверки C# и тесты Node.js-сервиса дерева. Docker может повторно использовать кеш предыдущей успешной сборки.

Дополнительные проверки на компьютере из корня проекта:

```bash
# Тесты Python-клиента
python3 -m unittest discover -s checks -p 'test_stage*.py' -v

# Тесты JavaScript: требуется Node.js на компьютере
node --test javascript/tree-service.test.js checks/compare-npm.test.js

# Проверка конфигурации Compose
docker compose config --quiet
```

Тесты отдельных компонентов используют в том числе подставные HTTP-ответы. Полный запуск с PostgreSQL и настоящим npm-реестром проверяется отдельно.

Для сравнения с npm CLI поддерживает `--json`, а скрипт `javascript/compare-npm.js` принимает два файла: результат проекта и вывод `npm ls --all --json`. Например:

```bash
COMPARE_DIR="$(mktemp -d)"
python3 python/hell.py --json examples/npm-small.csv > "$COMPARE_DIR/ours.json"
PACKAGE_SPEC="$(python3 -c 'import json,sys; print(json.load(open(sys.argv[1], encoding="utf-8"))["graph"]["root"])' "$COMPARE_DIR/ours.json")"
printf '%s\n' '{"name":"dependency-hell-comparison","version":"1.0.0","private":true}' > "$COMPARE_DIR/package.json"
npm install --prefix "$COMPARE_DIR" --ignore-scripts --omit=optional --omit=dev --package-lock=false --no-audit --no-fund "$PACKAGE_SPEC"
npm ls --prefix "$COMPARE_DIR" --all --json --omit=optional --omit=dev > "$COMPARE_DIR/npm-ls.json"
node javascript/compare-npm.js "$COMPARE_DIR/ours.json" "$COMPARE_DIR/npm-ls.json"
```

Для этой отдельной проверки требуются Node.js, npm и сеть на компьютере. npm работает во временной папке; основной алгоритм проекта использует HTTP-метаданные реестра. `npm ls` показывает логическое дерево, а не хронологию скачивания.

## Ограничения и диагностика

- В npm-режиме анализируются опубликованные `dependencies`; выбор версий реализован самостоятельно и не гарантирует полную совместимость со всеми правилами npm. На сравнение могут влиять lock-файлы, peer/optional-зависимости, платформа и дедупликация.
- Git-, URL-, файловые и ряд других источников зависимостей не поддерживаются и возвращают ошибку.
- Максимальный размер графа: **10 000 вершин и 50 000 рёбер**. Тестовый JSON читается с ограничением на число символов; размер ASCII-результата ограничен 4 МиБ.
- Приложение формирует **текст Mermaid и изображение SVG** из одного графа. SVG создаётся локально и не сохраняется в PostgreSQL. ASCII выводится только при `ascii_tree=true`. Для очень больших графов изображение может потребовать масштабирования в браузере.
- Если npm-запрос завершается `TLS handshake timeout`, проверьте сетевую доступность реестра из Docker и журналы `registry` и `graph`. Успешный `curl` на компьютере сам по себе не гарантирует доступ из контейнера.
- Если после обновления кода маршрут визуализации возвращает `404`, проверьте актуальность работающего API: `docker compose up --build -d api`. Команда `docker compose build` сама по себе не заменяет уже запущенный контейнер.

Полезные команды диагностики:

```bash
docker compose ps
docker compose logs --tail=100 api
docker compose logs --tail=100 registry graph
python3 python/hell.py --local config.csv
```

Локальная конфигурация предназначена для разработки: порты Compose привязаны к `127.0.0.1`, используются демонстрационные учётные данные базы и не настроена аутентификация API. Для развёртывания вне локального окружения потребуется отдельная настройка инфраструктуры и доступа.
