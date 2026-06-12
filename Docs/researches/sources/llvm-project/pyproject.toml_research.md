# Research: sources/llvm-project/pyproject.toml

## Purpose

`pyproject.toml` declares Python packaging and tooling metadata for the LLVM monorepo.

## Important APIs and Data Structures

The file defines `[build-system]` with `hatchling`, `[project]` metadata for package name `LLVM`, dynamic version extraction, `[tool.hatch.version]` pointing at `llvm/utils/lit/lit/__init__.py`, `[tool.uv] package = false`, Black exclusions, Pyright execution environment settings, and a `dev` dependency group containing `psutil>=7.2.2`.

## Control Flow

Python build frontends read the build-system table, Hatch extracts the version from source code, and development tools consume their own sections for formatting, type checking, or dependency grouping.

## Dependencies

It depends on Hatchling for build metadata, the `lit` Python module path existing for version extraction, Black, Pyright, uv semantics, and optional dev dependency resolution.

## Integration Points

This file connects LLVM's Python utilities, especially `lit`, to modern Python packaging and tool configuration.

## Risks

Version extraction breaks if the `lit` path or `__version__` expression changes. Tool settings are monorepo-wide and can affect unrelated Python subprojects.

## Test and Build Signals

Signals include successful `python -m build` metadata resolution, uv treating the repo as non-package workspace content, Black excluding `third-party/`, and Pyright using Python 3.8 for LLDB packages.
