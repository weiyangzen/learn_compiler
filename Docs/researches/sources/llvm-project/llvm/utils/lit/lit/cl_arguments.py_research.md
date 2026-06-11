# Research: sources/llvm-project/llvm/utils/lit/lit/cl_arguments.py

Source group: `group-007291-f6d3aaba0251`
Grouped report: `Docs/researches/groups/group-007291-f6d3aaba0251_research.md`

## `sources/llvm-project/llvm/utils/lit/lit/cl_arguments.py`
CLI definition for `lit`, including test selection, execution, output/reporting, sharding, retries, coverage, and experimental flags. Important pieces are enums `TestOrder`/`TestOutputLevel`, argparse actions `TestOutputAction` and `AliasAction`, and validators like `_positive_int`; `parse_args()` also merges `LIT_OPTS`, with environment variables intentionally overriding CLI by append order. Risk: cross-option coupling is nontrivial, especially output-level aliasing and shard validation.
