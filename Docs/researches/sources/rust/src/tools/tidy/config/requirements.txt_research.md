# Research: sources/rust/src/tools/tidy/config/requirements.txt

## Purpose

This generated Python requirements file pins external Python tools used by tidy extra checks: `clang-format` and `ruff`, with hashes for reproducible installation.

## Important APIs and Data Structures

Important data are pinned package/version lines for `clang-format==18.1.7` and `ruff==0.4.9`, each with multiple `sha256` hashes. Header comments record generation through `pip-compile --generate-hashes --strip-extras` from `requirements.in`.

## Control Flow

The tidy extra-check path creates or refreshes `build/venv`, installs this file with `pip install --require-hashes`, and copies it into the venv to detect future mismatches.

## Dependencies

Dependencies are Python, pip, package index resolution, and the tidy `extra_checks` module's virtualenv management. The file must remain synchronized with `requirements.in` and with code that invokes `ruff` and `clang-format`.

## Integration Points

It integrates with `--extra-checks=py:*` and `--extra-checks=cpp:fmt`. The Rust tidy code uses it to ensure consistent tool versions across local and CI runs.

## Risks

Risks include stale hashes, manual edits instead of regeneration, unavailable wheels for a platform, or version drift with `ruff.toml`/clang-format behavior expectations.

## Test and Build Signals

Signals are successful virtualenv creation and `pip install --require-hashes -r src/tools/tidy/config/requirements.txt`, followed by tidy Python and C++ extra checks.
