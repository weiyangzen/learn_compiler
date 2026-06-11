# Research: sources/llvm-project/llvm/lib/Target/X86/X86InstrAsmAlias.td

Source group: `group-006621-ccd28b89b71d`
Grouped report: `Docs/researches/groups/group-006621-ccd28b89b71d_research.md`

## `sources/llvm-project/llvm/lib/Target/X86/X86InstrAsmAlias.td`

Purpose: defines assembler-syntax aliases and mnemonic canonicalization for the X86 backend, mapping many accepted textual spellings onto canonical instruction records.

Important symbols/configuration:
- `InstAlias` entries provide operand-structured aliases, often mode-gated with `Requires<[...]>`.
- `MnemonicAlias` and helper classes like `CondCodeAlias` / `IntegerCondCodeMnemonicAlias` canonicalize alternate mnemonic spellings.
- Multiclasses such as `CMPCCXADD_Aliases`, `CCMP_Aliases`, `CTEST_Aliases`, `CMOV_SETCC_Aliases`, and `CFCMOV_Aliases` mass-generate conditional alias families.
- The file covers both AT&T and Intel syntax variants, including explicit variant tags like `"att"` and `"intel"`.

Dependencies/integration:
- Depends on concrete instruction names defined elsewhere (`IMUL16rri`, `DIV64m`, `SETCCr_EVEX`, `CMOV64rr_ND`, etc.), so it is a consumer layer over backend opcode definitions.
- Integrates with the assembler/parser/disassembler-facing frontend of LLVM MC by broadening accepted syntax without changing underlying encodings.
- Uses backend predicates like `In64BitMode`, `Not64BitMode`, `HasCMOV`-related mode gating indirectly through referenced instructions.

Risks:
- Alias ambiguity is a recurring concern; many aliases exist specifically to bias parsing toward the intended encoding or immediate width.
- Because aliases map multiple spellings onto one instruction, reordering or adding overlapping aliases can affect parser resolution unexpectedly.
- Some comments document known imperfections, e.g. `push`/`pop` sizing behavior in AT&T syntax.

Study notes:
- This file is best read as parser policy, not ISA semantics.
- The conditional-code alias generators are the key compression mechanism; they explain why so many alternate condition mnemonics are accepted.
- The `imul`, `div/idiv`, `test`, string-op, and `xchg` aliases are useful examples of how the frontend exposes implicit operands more ergonomically than the underlying instruction definitions do.
