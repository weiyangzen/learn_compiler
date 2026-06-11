# Research: sources/llvm-project/llvm/tools/llvm-rc/ResourceScriptCppFilter.cpp

Source group: `group-007212-cf57f82c7b23`
Grouped report: `Docs/researches/groups/group-007212-cf57f82c7b23_research.md`

## `sources/llvm-project/llvm/tools/llvm-rc/ResourceScriptCppFilter.cpp`
- Purpose: strips preprocessor directives and suppresses content originating from `.h` or `.c` files in preprocessed RC input.
- Important symbols: internal `Filter` class with `run()`, `parseLine()`, and `streamEof()`; public entrypoint `filterCppOutput(StringRef)`.
- Core logic: scans line by line, removes all preprocessor-marker lines, tracks current output mode from `#line` / `#` filename markers, and suppresses ordinary lines when the current source file extension is `h` or `c`.
- Dependencies: only needs `StringExtras` and basic LLVM string utilities.
- Integration role: preprocessing sanitation step for `llvm-rc`, preventing C declarations leaked from headers from reaching the RC parser.
- Risks: behavior depends on preprocessor line-marker shape and filename extension only; unusual markers or embedded quotes may not behave like all preprocessors. It also deliberately discards directive lines entirely.
- Study notes: the extension-based suppression is intentionally heuristic and modeled after `rc.exe` behavior described in comments.
