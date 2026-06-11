# Research: sources/llvm-project/llvm/test/CodeGen/BPF/assembler-disassembler.s

Source group: `group-006705-82aea94b77ae`
Grouped report: `Docs/researches/groups/group-006705-82aea94b77ae_research.md`

## `sources/llvm-project/llvm/test/CodeGen/BPF/assembler-disassembler.s`
- Purpose: comprehensive BPF assembler/disassembler round-trip test for arithmetic, branches, loads/stores, atomics, endian ops, helper calls, skb loads, and address-space casts.
- Key symbols/config: extensive `CHECK:` coverage against `llvm-mc --mcpu=v3` and `llvm-objdump --mattr=+alu32`.
- Dependencies/integration: broad ISA coverage test for both encoding and pretty-printing.
- Risks/study notes: comments document intentional disassembler quirks (`w1` vs `r1` rendering), which are important study notes when interpreting failures.
