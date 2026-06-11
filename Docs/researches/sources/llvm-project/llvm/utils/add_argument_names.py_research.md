# Research: sources/llvm-project/llvm/utils/add_argument_names.py

Source group: `group-007286-4193c8f13c0f`
Grouped report: `Docs/researches/groups/group-007286-4193c8f13c0f_research.md`

## `sources/llvm-project/llvm/utils/add_argument_names.py`
Purpose: In-place fixer for FileCheck lines that match LLVM IR function definitions, inserting synthetic argument names like `%0`, `%1`. Important logic is the large `TYPE` regex in `fix_string` plus `process_file`, which discovers valid check prefixes from `FileCheck` command lines; dependencies are only `re`/`sys`, and it integrates as a batch source-rewrite helper for tests. Risk/study: matching is heuristic and substring-based, so unusual IR syntax, quoted prefixes, or non-definition lines containing `define` can be mishandled.
