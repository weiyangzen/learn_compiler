# Research: sources/llvm-project/llvm/test/tools/llvm-objdump/ELF/RISCV/riscv-attributes.s

Source group: `group-007186-007f186b4a90`
Grouped report: `Docs/researches/groups/group-007186-007f186b4a90_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-objdump/ELF/RISCV/riscv-attributes.s`
Purpose: validates how objdump handles `.riscv.attributes` arch strings: malformed/noncanonical base ISA should error, unknown version numbers should be tolerated, and unknown extension names should not break ordinary decoding. The file is split into several mini-sources via `split-file`. Integration role is attribute parsing and diagnostics; risk is parser strictness changes.
