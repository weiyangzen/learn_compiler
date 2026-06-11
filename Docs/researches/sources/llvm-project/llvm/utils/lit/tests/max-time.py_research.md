# Research: sources/llvm-project/llvm/utils/lit/tests/max-time.py

Source group: `group-007292-ceb300649d5e`
Grouped report: `Docs/researches/groups/group-007292-ceb300649d5e_research.md`

## `sources/llvm-project/llvm/utils/lit/tests/max-time.py`
Simple overall-suite timeout regression. It runs the `Inputs/max-time` suite with `--max-time=5` and expects one skipped and one passed test with a timeout message. Purpose is whole-run timeout behavior rather than per-test cancellation.
