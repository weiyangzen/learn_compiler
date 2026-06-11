# Research: sources/llvm-project/llvm/utils/chunk-print-before-all.py

Source group: `group-007286-4193c8f13c0f`
Grouped report: `Docs/researches/groups/group-007286-4193c8f13c0f_research.md`

## `sources/llvm-project/llvm/utils/chunk-print-before-all.py`
Purpose: Splits `opt -print-before-all/-print-after-all -print-module-scope` logs into per-pass `.ll` chunks and optionally separates a trailing stack trace into `crashinfo.txt`. Important logic is `get_pass_name`, `print_chunk`, and the stdin state machine over `*** IR Dump Before/After ... ***`; integration is as a pipe consumer for pass-debug output. Risks: `pass_name` can be unset if input does not begin with a recognizable banner, and pass-name parsing is heuristic around pretty names and function annotations.
