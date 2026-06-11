# Research: sources/llvm-project/llvm/utils/llvm-gisel-cov.py

Source group: `group-007293-f162c2e81485`
Grouped report: `Docs/researches/groups/group-007293-f162c2e81485_research.md`

## `sources/llvm-project/llvm/utils/llvm-gisel-cov.py`
- Purpose: summarizes GlobalISel coverage binary data files by backend and optionally percentage of total rules.
- Important symbols/config: `backend_int_pair`, `FileFormatError`, `--num-rules BACKEND=NUM`; parser expects NUL-terminated backend names followed by 64-bit rule IDs ending with sentinel `2**64 - 1`.
- Dependencies: `argparse`, `struct`, binary coverage file format.
- Integration role: lightweight reporting tool for offline GlobalISel rule coverage artifacts.
- Risks: `backend_int_pair` checks `sep is None`, but `str.partition` never returns `None`; malformed `--num-rules` without `=` will fall through to later validation oddly. The percentage print expression is also wrong: string formatting happens before `* 100`, so it repeats the formatted string instead of multiplying the numeric ratio.
- Study notes: `covered_rules` keys are backend byte strings, not decoded text; this matters when matching `--num-rules` keys.
