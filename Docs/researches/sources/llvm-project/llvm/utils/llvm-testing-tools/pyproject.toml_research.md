# Research: sources/llvm-project/llvm/utils/llvm-testing-tools/pyproject.toml

Source group: `group-007293-f162c2e81485`
Grouped report: `Docs/researches/groups/group-007293-f162c2e81485_research.md`

## `sources/llvm-project/llvm/utils/llvm-testing-tools/pyproject.toml`
- Purpose: packaging metadata for Python-distributed LLVM testing tool wrappers.
- Important symbols/config: project name `llvm_testing_tools`, version `23.0.0`, package discovery under `src`, packaged data `binaries/*`, console scripts `split-file` and `FileCheck`.
- Dependencies: `setuptools`, `wheel`.
- Integration role: makes selected LLVM test binaries installable/invokable via Python package entry points.
- Risks: package assumes matching binaries exist in package data; script names shadow common system tools intentionally.
- Study notes: no dynamic versioning here; version is fixed in metadata.
