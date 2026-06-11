# Research: sources/perfetto/gn/standalone/toolchain/mac_find_llvm.py

Source group: `group-007461-f2770256ffd7`
Grouped report: `Docs/researches/groups/group-007461-f2770256ffd7_research.md`

## `sources/perfetto/gn/standalone/toolchain/mac_find_llvm.py`
- Uses `xcrun -f clang++` to discover the active Apple toolchain, then glob-searches for `lib/clang/*/lib/darwin` and prints SDK/toolchain info lines.
- It feeds `llvm.gni` on macOS. Risks: output mixes bytes/decoded strings, assumes a matching glob exists, and does only minimal error reporting.
