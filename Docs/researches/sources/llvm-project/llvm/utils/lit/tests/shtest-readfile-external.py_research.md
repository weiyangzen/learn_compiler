# Research: sources/llvm-project/llvm/utils/lit/tests/shtest-readfile-external.py

Source group: `group-007292-ceb300649d5e`
Grouped report: `Docs/researches/groups/group-007292-ceb300649d5e_research.md`

## `sources/llvm-project/llvm/utils/lit/tests/shtest-readfile-external.py`
External-shell regression for `%{readfile:...}` substitution, marked `ALLOW_RETRIES: 2` because of flakiness. It checks absolute/relative path substitution through `cat`, missing-file errors, and multiple substitutions on one line. Integration role is external-shell readfile expansion behavior.
