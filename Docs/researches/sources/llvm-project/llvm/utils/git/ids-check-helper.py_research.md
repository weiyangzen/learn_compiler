# Research: sources/llvm-project/llvm/utils/git/ids-check-helper.py

Source group: `group-007286-4193c8f13c0f`
Grouped report: `Docs/researches/groups/group-007286-4193c8f13c0f_research.md`

## `sources/llvm-project/llvm/utils/git/ids-check-helper.py`
Purpose: Runs the Interface Diff Tool (`idt`) on changed LLVM public headers to enforce `LLVM_ABI`/`LLVM_C_ABI`/`DEMANGLE_ABI` annotations and optionally prepare PR comments with suggested diffs. Important configuration is the `FILE_CATEGORIES` table mapping path prefixes to export macros and required include headers, plus `run_idt_on_files`, `get_changed_files`, and `check_for_diff`; integration is with `git diff`, `idt`, and `compile_commands.json`. Risks: it edits files in place via `--apply-fixits --inplace`, ignores per-file subprocess failure codes, and its path matching is simplified prefix logic rather than full glob semantics.
