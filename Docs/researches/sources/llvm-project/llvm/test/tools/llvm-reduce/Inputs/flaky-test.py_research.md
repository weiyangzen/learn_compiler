# Research: sources/llvm-project/llvm/test/tools/llvm-reduce/Inputs/flaky-test.py

Source group: `group-007189-970d38f22013`
Grouped report: `Docs/researches/groups/group-007189-970d38f22013_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-reduce/Inputs/flaky-test.py`
Purpose: Deliberately flaky interestingness test for `llvm-reduce`.

Important symbols/configuration: Uses `pathlib.Path(sys.argv[1]).touch(exist_ok=False)` so the first run succeeds and later runs fail if the file already exists.

Dependencies: Python stdlib `sys`, `pathlib`; depends on filesystem state external to the input under reduction.

Integration role: Demonstrates that an interestingness script can be nondeterministic, likely for tests around flaky-test detection or user guidance.

Risks: State leaks across runs by design. No cleanup. Behavior depends on writable path passed by the caller.

Study notes: The whole script is the side effect; no IR inspection happens.
