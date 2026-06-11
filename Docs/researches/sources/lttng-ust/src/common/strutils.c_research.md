# Research: sources/lttng-ust/src/common/strutils.c

Source group: `group-007371-602a8cac89d3`
Grouped report: `Docs/researches/groups/group-007371-602a8cac89d3_research.md`

## `sources/lttng-ust/src/common/strutils.c`
- Purpose: string/glob helpers implementing star-only glob detection and matching with escaping.
- Important symbols: `strutils_is_star_glob_pattern`, `strutils_is_star_at_the_end_only_glob_pattern`, `strutils_star_glob_match`, and internal `strutils_test_glob_pattern`.
- Dependencies/configuration: pure string logic using `assert`, `strlen`-style semantics, and explicit length bounds.
- Integration role: utility code likely used by filtering or name-matching paths elsewhere in UST.
- Risks: only `*` globbing is supported; retry/backtracking logic is correct-looking but subtle; escaped terminal backslashes are treated as pattern termination.
- Study notes: the long inline example in `strutils_star_glob_match` is the best guide to the retry strategy.
