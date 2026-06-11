# Research: sources/systemtap/testsuite/dg-extract-results.sh

Source group: `group-007667-467508a2a240`
Grouped report: `Docs/researches/groups/group-007667-467508a2a240_research.md`

## `sources/systemtap/testsuite/dg-extract-results.sh`
- Utility script for merging DejaGnu `.sum` or `.log` outputs, especially for parallelized runs.
- Important behavior: optional Python fast-path (`.py` sibling), option parsing (`-t`, `-l`, `-L`), secure temp dir creation, AWK-generated parsers for variants/summary aggregation, and special-case handling for `acats`.
- Dependencies: POSIX shell, `awk`, `grep`, `sort`, `head`, `tail`, `mktemp`; it mutates files if `grep --text` is unavailable.
- Risks/study notes: logic is text-format fragile and depends on DejaGnu output conventions; the fallback that rewrites input files to strip non-printables is notable.
