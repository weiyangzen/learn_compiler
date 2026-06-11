# Research: sources/llvm-project/llvm/test/MC/AMDGPU/literals.s

Source group: `group-006896-9eedc8a52ee9`
Grouped report: `Docs/researches/groups/group-006896-9eedc8a52ee9_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/literals.s`
Large cross-generation conformance suite for literal handling in AMDGPU MC. It covers float-vs-int expected operand types, inline constants, `lit(...)` and `lit64(...)` syntax, named inline values (`src_scc`, `src_vccz`, `src_execz`, `src_shared_base`, `src_private_limit`, etc.), constant-bus restrictions, assembler/disassembler round-trips, 64-bit literal support on newer GPUs, and exact encoding/diagnostic differences across `tahiti`, `bonaire`, `tonga`, `gfx900`, `gfx1100`, `gfx1200`, and `gfx1250`. Dependencies include `llvm-mc`, `FileCheck`, the `%extract-encodings` substitution from `lit.local.cfg`, and many architecture-specific prefixes. Integration role: this is a central regression net for operand parsing and encoding policy; risk is high maintenance cost because it hardcodes many target-specific spellings, warnings, and encoding forms.
