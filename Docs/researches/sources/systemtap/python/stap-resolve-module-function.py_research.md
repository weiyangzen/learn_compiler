# Research: sources/systemtap/python/stap-resolve-module-function.py

Source group: `group-007654-c3f243f87417`
Grouped report: `Docs/researches/groups/group-007654-c3f243f87417_research.md`

## `sources/systemtap/python/stap-resolve-module-function.py`
- Purpose: resolves SystemTap Python probe patterns into concrete `module function@file:line` targets by searching Python source files and walking their ASTs without importing them.
- Important symbols: `_find_wildcarded_modules()`, `_parse_function_pattern()`, `resolve_patterns()`, `_AstWalker`, `_ModuleInfo`, wildcard helpers `_stapre_escape()` and `_stapre_name_has_wildcard()`.
- Dependencies: `ast`, deprecated `imp`, `glob`, `os.path`, `re`, `sys`, `warnings`; relies on `sys.path` search semantics and source-only modules (`imp.PY_SOURCE`).
- Integration role: translator-side helper for Python probes, turning user patterns with module/function/file/line wildcards into a normalized list of breakpoint specs.
- Risks: uses deprecated `imp`; line-range logic appears fragile/buggy as written (`low += lines[0]` on strings, comparisons against raw strings/ints), and some range tests look inverted (`if dash:` treats `-1` truthily). It ignores C extensions/builtins and only handles `.py` sources.
- Study notes: AST walking records class-qualified function names and line numbers without executing target code, which is the key safety/property distinction from import-based discovery.
