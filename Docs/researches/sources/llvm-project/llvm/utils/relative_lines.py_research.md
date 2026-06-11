# Research: sources/llvm-project/llvm/utils/relative_lines.py

Source group: `group-007294-f01713591cf4`
Grouped report: `Docs/researches/groups/group-007294-f01713591cf4_research.md`

## `sources/llvm-project/llvm/utils/relative_lines.py`
- Purpose: rewrites absolute line-number references inside lit/FileCheck-style tests into relative forms like `%(line+N)` or `[[@LINE+N]]`, so tests survive source insertions.
- Key symbols/config: `--pattern` accepts repeated regexes compiled as byte patterns; `--near` limits conversions to nearby lines; `replace_one()` chooses lit vs FileCheck syntax by scanning the current line prefix for `RUN`/`DEFINE`; `replace_match()` reconstructs the whole regex match while replacing only captured groups.
- Dependencies / risks / study notes: uses `argparse`, `re`, raw binary file I/O; `line_number()` is dead code; the `UnicodeDecodeError` handler is ineffective for `open(..., "rb").read()`; `replace_match()` uses `global failures` even though `failures` is local to the per-file loop, which would break failure accounting; verbose logging prints `0` instead of the matched capture.
