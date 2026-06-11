# Research: sources/llvm-project/llvm/utils/gdb-scripts/prettyprinters.py

Source group: `group-007286-4193c8f13c0f`
Grouped report: `Docs/researches/groups/group-007286-4193c8f13c0f_research.md`

## `sources/llvm-project/llvm/utils/gdb-scripts/prettyprinters.py`
Purpose: GDB pretty-printer collection for common LLVM support/container types. Important printers cover `SmallString`, `StringRef`, `SmallVector`, `ArrayRef`, `Expected`, `DenseMap`, `StringMap`, `Twine`, `PointerIntPair`, `PointerUnion`, `ilist_node`, and `iplist/simple_ilist`, then register via `gdb.printing.register_pretty_printer`; integration is directly with GDB’s Python API and LLVM object layout. Risks: many printers depend on unstable internal layout details, several cases intentionally fall back or warn (`DenseMap` bucket skipping is disabled, `PointerUnion` decoding is heuristic), and GDB-version differences are explicitly worked around.
