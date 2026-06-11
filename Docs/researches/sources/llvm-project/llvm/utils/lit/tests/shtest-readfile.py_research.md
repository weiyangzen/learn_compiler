# Research: sources/llvm-project/llvm/utils/lit/tests/shtest-readfile.py

Source group: `group-007292-ceb300649d5e`
Grouped report: `Docs/researches/groups/group-007292-ceb300649d5e_research.md`

## `sources/llvm-project/llvm/utils/lit/tests/shtest-readfile.py`
Internal-shell counterpart to the previous test, also marked `ALLOW_RETRIES: 2`. It validates that `%{readfile:...}` is expanded in executed commands, that missing files produce a clear error, and that environment propagation still works. Purpose is internal-shell readfile substitution behavior.
