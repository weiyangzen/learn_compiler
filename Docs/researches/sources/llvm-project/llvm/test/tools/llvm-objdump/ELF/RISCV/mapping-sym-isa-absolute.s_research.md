# Research: sources/llvm-project/llvm/test/tools/llvm-objdump/ELF/RISCV/mapping-sym-isa-absolute.s

Source group: `group-007186-007f186b4a90`
Grouped report: `Docs/researches/groups/group-007186-007f186b4a90_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-objdump/ELF/RISCV/mapping-sym-isa-absolute.s`
Purpose: verifies absolute `.option arch, rv64gc_v` emits a parseable ISA mapping symbol and objdump uses it for region-local decoding. Key pattern is `nop`, then V-enabled `vadd.vv`, then `nop` after `.option pop`. Integration role is per-region ISA switching driven by mapping symbols; risk is normalization/parsing of emitted arch strings.
