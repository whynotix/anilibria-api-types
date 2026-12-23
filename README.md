# anilibria-api-types

[RU](https://github.com/whynotix/anilibria-api-types/tree/main/.github/README.ru_RU.md) | EN

[![pypi](https://img.shields.io/pypi/v/anilibria-api-types.svg)](https://pypi.org/project/anilibria-api-types/) [![license](https://img.shields.io/github/license/whynotix/anilibria-api-types
)](https://github.com/whynotix/anilibria-api-types/blob/main/LICENSE) [![Python](https://img.shields.io/pypi/pyversions/anilibria-api-types.svg)](https://pypi.org/project/anilibria-api-types/)

Typed Pydantic-style stubs for the **AniLibria API** — method, enum, response, and error classes generated from the [OpenAPI schema](https://aniliberty.top/storage/api/docs/v1?aniliberty-api-v1-docs.json). The committed files under `anilibria_api_types/codegen/` are the deliverable, so running codegen and committing the diff is the work.

## Setup

- Python `>=3.13,<4.0.0` (via [Poetry](https://python-poetry.org/)).
- Install the project and optional development dependencies with `poetry install --with dev`.
- `.env` with `MAIN_FOLDER_NAME` (see `.env.example`); `anilibria_api_types/config.py` reads it and fails without it.

  ```bash
  cp .env.example .env
  ```

Keep `pyproject.toml` and `poetry.lock` synchronized after dependency or dependency-group changes with `poetry lock`.

## Run codegen

```bash
poetry run python -m anilibria_api_types.scripts.generate_methods
poetry run python -m anilibria_api_types.scripts.generate_enums
poetry run python -m anilibria_api_types.scripts.generate_errors
poetry run python -m anilibria_api_types.scripts.generate_responses
```

The package is a PEP 420 namespace package, so run modules with `-m` from the repository root.

Run the whole pipeline (downloads the schema, then all four generators — requires network):

```bash
poetry run python -m anilibria_api_types.main
```

Each generator writes to `anilibria_api_types/codegen/{methods,enums,errors,responses}/`. The schema is cached at `anilibria_api_types/temp/schema.json` (gitignored); re-download it via `validate_schema/download_schema.py`.

The committed codegen output is normalized with Ruff after generation:

```bash
poetry run ruff check --fix --unsafe-fixes --exit-zero anilibria_api_types/codegen
poetry run ruff format anilibria_api_types/codegen
```

## How it works

- Each generator is an independent entrypoint in `anilibria_api_types/scripts/`.
- Type mapping is centralized in `anilibria_api_types/utils/type_map.py:get_type_map`.
- Enum classes are named from the dotted schema path (e.g. `enums.anime.releases.release.ageRating` → `AnimeReleasesReleaseAgeRating`), grouped per category.
- Response models share a single file, `anilibria_api_types/codegen/responses/models.py`, because the schema's data graph has cycles.
- Generated method classes import a handwritten `BaseMethod` from `anilibria_api_types.methods.base_method`.

## CI

- `.github/workflows/codegen-refresh.yml` (monthly, on the first day at 03:00 UTC, plus manual runs): regenerates codegen on `dev`, bumps the patch version when generated files change, refreshes `poetry.lock`, and opens a PR targeting `dev`.
- `.github/workflows/apply-ruff-style.yml` (weekly on Monday at 04:00 UTC, plus manual runs): applies Ruff fixes and formatting and opens a style PR targeting `dev`.
- `.github/workflows/automatic-release.yml`: after a version change reaches `main`, creates a GitHub Release when the version is newer than the latest stable tag.
- `.github/workflows/python-publish.yml`: builds and publishes to PyPI through Trusted Publishing when a GitHub Release is published or through the release workflow.

## License

Licensed under [The Unlicense](https://unlicense.org/).
