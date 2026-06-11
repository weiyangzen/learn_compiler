# Research: sources/llvm-project/llvm/lib/Target/X86/X86InstrSNP.td

Source group: `group-006624-aad0781c88fd`
Grouped report: `Docs/researches/groups/group-006624-aad0781c88fd_research.md`

## `sources/llvm-project/llvm/lib/Target/X86/X86InstrSNP.td`
- Purpose: defines AMD Secure Nested Paging instructions and their aliases.
- Important symbols/configuration:
  - Instructions: `PSMASH`, `PVALIDATE64`, `PVALIDATE32`, `RMPUPDATE`, `RMPADJUST`, `RMPQUERY`.
  - All use `WriteSystem`; unlike SGX, these defs heavily encode implicit register protocols with `Uses`/`Defs` on `RAX/EAX`, `RCX/ECX`, `RDX/EDX`, and `EFLAGS`.
  - Mode split is explicit for `PVALIDATE64` vs `PVALIDATE32`.
  - `InstAlias` entries expose user-facing operandless spellings that document the architectural fixed-register calling convention.
- Dependencies: predicate/mode infrastructure (`In64BitMode`, `Not64BitMode`), generic instruction template, TB plus `XS`/`XD` prefixes.
- Integration role: MC/assembler/disassembler surface for SNP operations, with enough implicit register metadata for machine-level correctness.
- Risks:
  - The visible instructions have no explicit operands, so the implicit `Uses`/`Defs` are the entire contract; mistakes there would be severe.
  - Aliases can hide the fixed-register nature unless the reader notices the attached register spellings.
- Study notes: this file is a good example of X86 system instructions whose “real operands” are architectural registers rather than explicit machine operands.
