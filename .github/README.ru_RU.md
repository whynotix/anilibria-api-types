# anilibria-api-types

RU | [EN](https://github.com/whynotix/anilibria-api-types/tree/main/README.md)

[![pypi](https://img.shields.io/pypi/v/anilibria-api-types.svg)](https://pypi.org/project/anilibria-api-types/) [![license](https://img.shields.io/github/license/whynotix/anilibria-api-types
)](https://github.com/whynotix/anilibria-api-types/blob/main/LICENSE) [![Python](https://img.shields.io/pypi/pyversions/anilibria-api-types.svg)](https://pypi.org/project/anilibria-api-types/)



Типизированные Pydantic-стабы для **AniLibria API** — классы методов, enum-ов, ответов и ошибок, генерируемые из [OpenAPI-схемы](https://aniliberty.top/storage/api/docs/v1?aniliberty-api-v1-docs.json). Закоммиченные файлы в `anilibria_api_types/codegen/` и есть результат работы, поэтому запуск codegen и коммит diff - и есть суть задачи.

## Требования

- Python `>=3.13,<4.0.0` (через [Poetry](https://python-poetry.org/)).
- Установите проект и необязательные зависимости для разработки командой `poetry install --with dev`.
- `.env` с `MAIN_FOLDER_NAME` (см. `.env.example`); `anilibria_api_types/config.py` читает его и падает без него.

  ```bash
  cp .env.example .env
  ```

После изменений зависимостей или групп зависимостей синхронизируйте `pyproject.toml` и `poetry.lock` командой `poetry lock`.

## Запуск codegen

```bash
poetry run python -m anilibria_api_types.scripts.generate_methods
poetry run python -m anilibria_api_types.scripts.generate_enums
poetry run python -m anilibria_api_types.scripts.generate_errors
poetry run python -m anilibria_api_types.scripts.generate_responses
```

Пакет является namespace-пакетом PEP 420, поэтому запускайте модули через `-m` из корня репозитория.

Или запустите весь конвейер (загрузит схему, затем запустит все четыре генератора — нужна сеть):

```bash
poetry run python -m anilibria_api_types.main
```

Каждый генератор пишет в `anilibria_api_types/codegen/{methods,enums,errors,responses}/`. Схема кэшируется в `anilibria_api_types/temp/schema.json` (gitignored); заново скачать её можно через `validate_schema/download_schema.py`.

Закоммиченное содержимое codegen нормализуется Ruff после генерации:

```bash
poetry run ruff check --fix --unsafe-fixes --exit-zero anilibria_api_types/codegen
poetry run ruff format anilibria_api_types/codegen
```

## Как это работает

- Каждый генератор — независимая точка входа в `anilibria_api_types/scripts/`.
- Маппинг типов централизован в `anilibria_api_types/utils/type_map.py:get_type_map`.
- Enum-классы именуются по точечному пути схемы (например, `enums.anime.releases.release.ageRating` → `AnimeReleasesReleaseAgeRating`), сгруппированы по категориям.
- Модели ответов находятся в одном файле, `anilibria_api_types/codegen/responses/models.py`, потому что в графе данных схемы есть циклы.
- Сгенерированные классы методов импортируют написанный вручную `BaseMethod` из `anilibria_api_types.methods.base_method`.

## CI

- `.github/workflows/codegen-refresh.yml` (ежемесячно, в первое число в 03:00 UTC, а также вручную): перегенерирует codegen в ветке `dev`, увеличит patch-версию при изменении сгенерированных файлов, обновит `poetry.lock` и откроет PR в `dev`.
- `.github/workflows/apply-ruff-style.yml` (еженедельно по понедельникам в 04:00 UTC, а также вручную): применяет исправления и форматирование Ruff и открывает PR со стилем в `dev`.
- `.github/workflows/automatic-release.yml`: после попадания новой версии в `main` создаёт GitHub Release, если версия новее последнего стабильного тега.
- `.github/workflows/python-publish.yml`: собирает и публикует пакет в PyPI через Trusted Publishing при публикации GitHub Release или из workflow релиза.

## Лицензия

Лицензировано под [The Unlicense](https://unlicense.org/).
