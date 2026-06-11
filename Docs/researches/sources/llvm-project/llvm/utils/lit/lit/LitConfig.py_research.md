# Research: sources/llvm-project/llvm/utils/lit/lit/LitConfig.py

Source group: `group-007290-0aec4a077889`
Grouped report: `Docs/researches/groups/group-007290-0aec4a077889_research.md`

## `sources/llvm-project/llvm/utils/lit/lit/LitConfig.py`
Defines `LitConfig`, shared per lit invocation, handling config filenames, diagnostics, valgrind args, bash/tool lookup, per-test timeout/coverage settings, and cached command execution; it also registers `diff_test_updater`. Risk/study: this is the central runtime config object, and several constructor defaults are mutable (`parallelism_groups={}`), so long-lived mutation bugs are possible.
