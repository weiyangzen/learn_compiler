# Research: sources/llvm-project/third-party/benchmark/pyproject.toml

## Purpose
Defines Python packaging metadata and tool configuration for the `google_benchmark` Python bindings.

## Important APIs/Data Structures
Important configuration blocks are `[build-system]`, `[project]`, `[project.optional-dependencies]`, `[tool.setuptools]`, `[tool.setuptools.packages.find]`, `[tool.setuptools.dynamic]`, `[tool.setuptools_scm]`, `[tool.mypy]`, and `[tool.ruff]`.

## Control Flow
Python packaging frontends read `[build-system]` to use `setuptools.build_meta`, then load dynamic readme/version data and package discovery from `bindings/python`. Static analysis tools read mypy and ruff settings independently.

## Dependencies
Build requirements include `setuptools`, `setuptools-scm[toml]`, and `wheel`. Runtime dependency is `absl-py>=0.7.1`; development optional dependency is `pre-commit>=3.3.3`.

## Integration Points
Works with `setup.py`, which supplies a Bazel-backed extension module build. The package directory points at `bindings/python`, and project URLs connect the package to the upstream benchmark repository and docs.

## Risks
Packaging assumes the Python bindings tree and Bazel extension target are present. Strict mypy/ruff settings can fail CI for bindings even when the C++ library builds. Dynamic versioning requires setuptools-scm metadata, so source distributions without VCS metadata need generated version data to be present.

## Test/Build Signals
Signals include successful `pip build` or wheel creation, importability of `google_benchmark`, mypy passing with Python 3.11 settings, and ruff passing with the configured source root and line-length choices.
