# Research: sources/llvm-project/llvm/test/tools/llvm-dwarfdump/X86/debug-verify-object.s

Source group: `group-006998-4e0b67c5dafa`
Grouped report: `Docs/researches/groups/group-006998-4e0b67c5dafa_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-dwarfdump/X86/debug-verify-object.s`
- Purpose/role: end-to-end object verification case for a CU using `DW_AT_ranges` over two code sections.
- Key points: `.debug_ranges` spans functions `f` and `g`, with CU low PC zero and range list driving coverage. This is a positive test that relocated object addresses and range lists coexist cleanly under `--verify`.
