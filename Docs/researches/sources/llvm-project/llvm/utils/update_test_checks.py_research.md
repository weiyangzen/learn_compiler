# Research: sources/llvm-project/llvm/utils/update_test_checks.py

Source group: `group-007295-e00f64baf471`
Grouped report: `Docs/researches/groups/group-007295-e00f64baf471_research.md`

## `sources/llvm-project/llvm/utils/update_test_checks.py`
- Purpose: the generic LLVM IR/`opt`-style check generator for regression tests, with support for globals, function-level filtering, attribute scrubbing, and variable-name preservation/reset.
- Key symbols/config: `update_test`, `common.FunctionTestBuilder`, `common.add_ir_checks`, `common.add_global_checks`; CLI flags include `--tool`, `--tool-binary`, `--check-globals`, `--function-signature`, `--reset-variable-names`, `--check-inst-comments`.
- Dependencies/integration: foundational script in the `UpdateTestChecks` ecosystem; uses `common` regexes/scrubbers/generalizers and `common.itertests`.
- Risks/study notes: RUN-line preprocessing around `%if` is intentionally partial; prefix handling still notes imperfect multi-prefix commoning; global check emission before/after functions can be subtle when tests mix declarations, globals, and function filters.
