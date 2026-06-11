# Research: sources/perfetto/include/perfetto/public/abi/export.h

Source group: `group-007464-dfcf7f7ed705`
Grouped report: `Docs/researches/groups/group-007464-dfcf7f7ed705_research.md`

## `sources/perfetto/include/perfetto/public/abi/export.h`
- Purpose: symbol visibility control for the Perfetto SDK shared library.
- Key symbols/config: `PERFETTO_INTERNAL_DLL_EXPORT`, `PERFETTO_INTERNAL_DLL_IMPORT`, `PERFETTO_SDK_EXPORT`, gating macros `PERFETTO_SDK_DISABLE_SHLIB_EXPORT` and `PERFETTO_SHLIB_SDK_IMPLEMENTATION`.
- Dependencies/integration: used across all public ABI declarations.
- Risks/study notes: comments mention `PERFETTO_SDK_SHLIB_IMPLEMENTATION` but code checks `PERFETTO_SHLIB_SDK_IMPLEMENTATION`; worth verifying this naming is intentional, because mismatch would silently break export/import annotations.
