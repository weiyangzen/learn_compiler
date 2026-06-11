# Research: sources/llvm-project/llvm/test/tools/llvm-symbolizer/Inputs/coff-dwarf.cpp

Source group: `group-007189-970d38f22013`
Grouped report: `Docs/researches/groups/group-007189-970d38f22013_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-symbolizer/Inputs/coff-dwarf.cpp`
Purpose: Source used to generate a COFF executable with DWARF debug info.

Important symbols/configuration: `foo()` is `__declspec(noinline)` and calls `puts` twice; `bar()` is `static` and intended to inline into `main()`.

Dependencies: `clang-cl`, `lld-link`, CRT import of `puts`.

Integration role: Produces an input binary for symbolizer tests around COFF+DWARF, inlining, and source/line lookup.

Risks: Test intent depends on optimizer actually inlining `bar()` and not `foo()`.

Study notes: The build comment is part of the fixture contract.
