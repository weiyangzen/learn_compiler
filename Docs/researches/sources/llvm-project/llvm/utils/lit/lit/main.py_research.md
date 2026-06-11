# Research: sources/llvm-project/llvm/utils/lit/lit/main.py

Source group: `group-007291-f6d3aaba0251`
Grouped report: `Docs/researches/groups/group-007291-f6d3aaba0251_research.md`

## `sources/llvm-project/llvm/utils/lit/lit/main.py`
Top-level program flow: parse args, create `LitConfig`, discover tests, filter/order/shard them, run them, record times, post-process gtest shards, print summaries, and emit reports. Important helpers are `create_params`, `determine_order`, `filter_by_shard`, `mark_xfail`, `mark_unsupported`, `run_tests`, `execute_in_tmp_dir`, and `print_results`. Integration role: orchestrator across nearly all modules. Risk: many post-discovery mutations of test objects and environment state.
