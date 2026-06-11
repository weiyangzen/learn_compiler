# Research: sources/llvm-project/llvm/test/tools/llvm-symbolizer/Inputs/flush-output.py

Source group: `group-007189-970d38f22013`
Grouped report: `Docs/researches/groups/group-007189-970d38f22013_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-symbolizer/Inputs/flush-output.py`
Purpose: Driver script ensuring `llvm-symbolizer` flushes one response per input line.

Important symbols/configuration: Spawns symbolizer with `-f=none --output-style=GNU`, writes `0\n` then `bad\n`, flushes stdin after each, reads one line after each, and kills the subprocess after 20 seconds via watchdog if it hangs.

Dependencies: Python `subprocess`, `threading`, `os`, `sys`; external symbolizer binary and object file.

Integration role: End-to-end harness for interactive streaming behavior.

Risks: Uses `os._exit(1)` in watchdog, which is intentionally abrupt. Assumes one-line output per query with the chosen flags.

Study notes: This is about pipe flushing and deadlock avoidance, not symbol quality.
