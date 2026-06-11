# Research: sources/llvm-project/llvm/utils/lit/tests/Inputs/shtest-ulimit/print_limits.py

Source group: `group-007292-ceb300649d5e`
Grouped report: `Docs/researches/groups/group-007292-ceb300649d5e_research.md`

## `sources/llvm-project/llvm/utils/lit/tests/Inputs/shtest-ulimit/print_limits.py`
Prints `RLIMIT_AS`, `RLIMIT_NOFILE`, `RLIMIT_STACK`, and `RLIMIT_FSIZE` via `resource.getrlimit`. Integration role is observing side effects of `ulimit` commands in test scripts. POSIX dependency is explicit through the `resource` module.
