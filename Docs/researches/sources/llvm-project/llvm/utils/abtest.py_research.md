# Research: sources/llvm-project/llvm/utils/abtest.py

Source group: `group-007286-4193c8f13c0f`
Grouped report: `Docs/researches/groups/group-007286-4193c8f13c0f_research.md`

## `sources/llvm-project/llvm/utils/abtest.py`
Purpose: A/B-isolation utility for miscompiles, either across whole files in `before/` vs `after/` or function bodies inside one `.s` file. Key pieces: `check_sanity`, `check_sequentially`, `check_bisect`, `extract_functions`, `replace_functions`, `prepare_files`, `prepare_functions`; integration is via external `link_test`/`--test` and optional response-file mode; main risks are `shell=True` command construction in `testrun`, hard-coded temp paths like `/tmp/combined2.s`, and fragile assembly markers (` -- Begin function ...` / ` -- End function`).
