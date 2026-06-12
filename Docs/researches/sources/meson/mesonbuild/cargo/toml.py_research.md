# Research: sources/meson/mesonbuild/cargo/toml.py

## Purpose

`toml.py` provides TOML loading for Cargo manifests and lockfiles. It selects an available TOML implementation, preserves useful parse diagnostics, and falls back to an external `toml2json` command when no Python TOML module is available.

## Important APIs and Data Structures

- Module globals `tomllib` and `toml2json` record the selected parser backend.
- `TomlImplementationMissing` reports that neither `tomllib`/`tomli` nor `toml2json` is available.
- `CargoTomlError` wraps TOML parse failures while preserving filename and, when available, line/column information.
- `load_toml(filename)` returns a `dict[str, object]` parsed from a TOML file.

## Control Flow

At import time, the module tries `tomllib`, then `tomli`; if neither imports, it searches `PATH` for `toml2json`. `load_toml()` uses the Python module path when available, opening the file in binary mode and translating `TOMLDecodeError` into `CargoTomlError`. If only `toml2json` is available, it runs the command with `Popen_safe()`, raises `CargoTomlError` on nonzero exit, and parses stdout as JSON.

## Dependencies

The module depends on `importlib`, `shutil`, `json`, Meson's `MesonException`, and `Popen_safe`. It relies on either Python's standard `tomllib`, PyPI `tomli`, or an external `toml2json` executable.

## Integration Points

`cargo/interpreter.py` calls `load_toml()` for `Cargo.toml` and `Cargo.lock`. `cargo/__init__.py` re-exports `TomlImplementationMissing` for package-level users. The returned dictionaries feed `cargo/raw.py` typing casts and `cargo/manifest.py` normalization.

## Risks

Backend differences can affect accepted TOML syntax or error formatting. The external `toml2json` fallback lacks the environment-aware program lookup Meson normally uses and may not exist in cross or isolated environments. JSON fallback errors do not carry TOML line/column information. Parse errors from older TOML libraries may not expose structured `msg`, `lineno`, and `colno` attributes.

## Test and Build Signals

Tests should cover successful loading through `tomllib` or `tomli`, malformed TOML diagnostics with file and location data, missing-backend behavior, and the `toml2json` fallback path. Cargo interpreter smoke tests indirectly verify this loader whenever manifests and lockfiles are read.
