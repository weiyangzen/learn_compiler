# Research: sources/llvm-project/llvm/test/tools/llvm-reduce/Inputs/llvm-as-and-filecheck.py

Source group: `group-007189-970d38f22013`
Grouped report: `Docs/researches/groups/group-007189-970d38f22013_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-reduce/Inputs/llvm-as-and-filecheck.py`
Purpose: Helper to assemble textual LLVM IR and run `FileCheck` only if parsing succeeds.

Important symbols/configuration: Positional CLI contract is `llvm-as`, `FileCheck`, then `FileCheck` args, then input IR. Produces `<ir>.bc`, runs `llvm-as -o`, and if assembly fails exits `0` after printing placeholder `stdout/stderr` handles.

Dependencies: External `llvm-as` and `FileCheck`; Python `subprocess`.

Integration role: Lets reduce tests define interestingness as “valid IR that also matches FileCheck”.

Risks: `Popen` does not capture stdout/stderr, so printed `assemble.stderr` / `.stdout` will be `None`. Exiting `0` on assembler failure is intentional but nonobvious: invalid IR is treated as uninteresting rather than test failure.

Study notes: Important subtlety is the success criterion split: parse first, then textual match against the original `.ll`.
