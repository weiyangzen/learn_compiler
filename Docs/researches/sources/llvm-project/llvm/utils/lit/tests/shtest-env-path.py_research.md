# Research: sources/llvm-project/llvm/utils/lit/tests/shtest-env-path.py

Source group: `group-007292-ceb300649d5e`
Grouped report: `Docs/researches/groups/group-007292-ceb300649d5e_research.md`

## `sources/llvm-project/llvm/utils/lit/tests/shtest-env-path.py`
Verifies that `env` can set `PATH` so a shell script is found and run. It is restricted to Linux/Darwin because the fixture uses `/bin/sh`. Purpose is PATH propagation in the builtin `env` command.
