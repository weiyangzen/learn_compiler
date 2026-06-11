# Research: sources/llvm-project/llvm/utils/lit/lit/display.py

Source group: `group-007291-f6d3aaba0251`
Grouped report: `Docs/researches/groups/group-007291-f6d3aaba0251_research.md`

## `sources/llvm-project/llvm/utils/lit/lit/display.py`
Implements runtime progress and per-test result display. `create_display()` chooses a no-op display or progress-backed `Display`; `ProgressPredictor` estimates completion based on prior timings; `shouldPrintInfo()` gates result verbosity. Integration role: `main.run_tests()` wires `Display.update` as the progress callback. Risk: display logic depends on retry/flaky metadata and stdout encoding quirks.
