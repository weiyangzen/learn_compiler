# Research: sources/llvm-project/llvm/test/tools/llvm-dwarfdump/X86/verify_dwarf5_debug_line.yaml

Source group: `group-007000-4a1756fcae66`
Grouped report: `Docs/researches/groups/group-007000-4a1756fcae66_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-dwarfdump/X86/verify_dwarf5_debug_line.yaml`
Purpose: smoke test that a real DWARF v5 line table produced by `llvm-mc` verifies cleanly. Visible source is normal x86_64 assembly with `.file`/`.loc` directives plus `.debug_str_offsets`; integration is assembler-generated v5 `.debug_line` and dwarfdump verifier compatibility, and the interesting study point is that the test trusts MC to synthesize most debug sections rather than spelling them out.
