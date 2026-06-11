# Research: sources/llvm-project/llvm/utils/update_cc_test_checks.py

Source group: `group-007294-f01713591cf4`
Grouped report: `Docs/researches/groups/group-007294-f01713591cf4_research.md`

## `sources/llvm-project/llvm/utils/update_cc_test_checks.py`
- Purpose: regenerates LLVM IR FileCheck assertions for C/C++ Clang tests, including mapping source functions to emitted mangled IR names using Clang’s JSON AST.
- Key symbols/config: `SUBST` expands `%clang`, `%clang_cc1`, and `%clangxx`; `get_line2func_list()` parses AST JSON to map source lines to functions; `update_test()` parses RUN lines, invokes clang/optional opt, builds function/global/TBAA dictionaries, and reinserts checks.
- Dependencies / risks / study notes: depends on clang, optionally opt, and `UpdateTestChecks.common`; this is a heuristic-heavy updater because generated functions, templates, globals prefixes, and extra pipelines all affect mapping; good study point is how it reconciles source-level declarations with emitted IR check labels.
