# Research: sources/llvm-project/llvm/test/MC/COFF/stdin.py

Source group: `group-006912-7917a35bf882`
Grouped report: `Docs/researches/groups/group-006912-7917a35bf882_research.md`

## `sources/llvm-project/llvm/test/MC/COFF/stdin.py`
Purpose: helper script for a lit regression that runs `llvm-mc` with stdout starting at a non-zero file offset. Important symbols/config are `argparse`, `subprocess.run`, `mc_stdout.seek(4)`, and reading the tool path from `stdin`; integration is test harness support for `WinCOFFObjectWriter.cpp`, with the main study note that it targets assertion safety when output streams are not positioned at zero.
