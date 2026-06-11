# Research: sources/llvm-project/llvm/utils/lit/tests/diff-test-update.py

Source group: `group-007292-ceb300649d5e`
Grouped report: `Docs/researches/groups/group-007292-ceb300649d5e_research.md`

## `sources/llvm-project/llvm/utils/lit/tests/diff-test-update.py`
Broader `--update-tests` integration test. It copies multiple `.in` fixtures to `.test`, runs lit with `-v`, diffs rewritten tests to golden `.out` files, and checks stderr/stdout notes about copied output targets, ambiguous source/target deduction, split-comment handling, and whitespace-in-filename cases. Integration role is validating update-diff heuristics and file rewriting. Risk/study note: path parsing and exact message text are central here.
