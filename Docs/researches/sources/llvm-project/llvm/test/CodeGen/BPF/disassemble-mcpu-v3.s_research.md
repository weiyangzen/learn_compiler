# Research: sources/llvm-project/llvm/test/CodeGen/BPF/disassemble-mcpu-v3.s

Source group: `group-006705-82aea94b77ae`
Grouped report: `Docs/researches/groups/group-006705-82aea94b77ae_research.md`

## `sources/llvm-project/llvm/test/CodeGen/BPF/disassemble-mcpu-v3.s`
- Purpose: verifies that `llvm-objdump --mcpu=v3` implicitly enables ALU32 decoding while `--mcpu=v2` does not.
- Key symbols/config: contrasting `V2` vs `V3` FileCheck prefixes around the same object file.
- Dependencies/integration: disassembler feature-selection regression test.
- Risks/study notes: small but important because it validates target CPU feature defaults, not instruction encoding itself.
