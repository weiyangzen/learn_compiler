# Research: sources/llvm-project/llvm/test/tools/llvm-reduce/remove-bbs-sequence.py

Source group: `group-007189-970d38f22013`
Grouped report: `Docs/researches/groups/group-007189-970d38f22013_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-reduce/remove-bbs-sequence.py`
Purpose: Interestingness script based on `opt -passes=print<loops>` output.

Important symbols/configuration: Runs `opt` on `sys.argv[1]`, captures stdout/stderr, then checks stderr for substring `Loop at depth 1 containing`.

Dependencies: External `opt`; Python `subprocess`, `sys`.

Integration role: Used to reduce IR while preserving a particular loop-analysis observation.

Risks: `pattern` is assigned but unused in the containment test against `opt.stderr.decode()`, though the literal is duplicated equivalently. Depends on `opt` being on PATH and on diagnostics going to stderr.

Study notes: The script shows that reduction predicates can target analysis text, not program behavior.
