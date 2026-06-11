# Research: sources/llvm-project/llvm/test/tools/llvm-symbolizer/Inputs/fission-ranges.cc

Source group: `group-007189-970d38f22013`
Grouped report: `Docs/researches/groups/group-007189-970d38f22013_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-symbolizer/Inputs/fission-ranges.cc`
Purpose: Split-DWARF source crafted to force address-range based lookup in a shared object.

Important symbols/configuration: `inlined_f()` is `static inline`; `main()` returns it. Build recipe mixes GCC and Clang, ASan, PIC, split DWARF, and strips `.debug_aranges`.

Dependencies: GCC/Clang toolchain, `objcopy`, shared linking.

Integration role: Tests symbolizer fallback to range-based DWARF data when `.debug_aranges` is absent.

Risks: Highly toolchain-sensitive generation procedure; comments are part of the fixture definition.

Study notes: The source is trivial; the build pipeline creates the hard case.
