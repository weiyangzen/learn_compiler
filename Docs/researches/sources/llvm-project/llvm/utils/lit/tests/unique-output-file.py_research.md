# Research: sources/llvm-project/llvm/utils/lit/tests/unique-output-file.py

Source group: `group-007292-ceb300649d5e`
Grouped report: `Docs/researches/groups/group-007292-ceb300649d5e_research.md`

## `sources/llvm-project/llvm/utils/lit/tests/unique-output-file.py`
Tests `--use-unique-output-file-name` for result files. It shows that without the option an existing XUnit file is overwritten, while with the option the original is preserved and a new uniquely suffixed file is created. Integration role is safe output-file handling.
