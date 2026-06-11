# Research: sources/llvm-project/llvm/utils/lit/lit/DiffUpdater.py

Source group: `group-007290-0aec4a077889`
Grouped report: `Docs/researches/groups/group-007290-0aec4a077889_research.md`

## `sources/llvm-project/llvm/utils/lit/lit/DiffUpdater.py`
Implements `diff_test_updater` and helpers (`NormalFileTarget`, `SplitFileTarget`, `get_source_and_target`) to auto-update tests when a failed command is `diff`, including split-file slices. Role is lit’s `--update-tests` mechanism for a common pattern. Risk/study: heuristics are intentionally narrow and can rewrite checked-in tests in place, so misclassification is the main risk.
