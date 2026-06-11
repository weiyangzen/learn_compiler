# Research: sources/llvm-project/llvm/test/MC/PowerPC/ppc64-encoding-ext.s

Source group: `group-006931-dea99656540d`
Grouped report: `Docs/researches/groups/group-006931-dea99656540d_research.md`

## `sources/llvm-project/llvm/test/MC/PowerPC/ppc64-encoding-ext.s`

Purpose: LLVM MC regression/coverage test for PowerPC64 extended mnemonics and operand aliases. It verifies that `llvm-mc --show-encoding` accepts many PPC64 assembler spellings and lowers them to the expected base instruction encodings, for both big-endian (`CHECK-BE`) and little-endian (`CHECK-LE`) targets.

Important configuration and symbols:
- `# RUN:` lines drive two assembler invocations:
  - `-triple powerpc64-unknown-unknown`
  - `-triple powerpc64le-unknown-unknown`
- `FileCheck` prefixes `CHECK-BE` and `CHECK-LE` validate byte order differences and, for relocatable branches, emitted fixup kinds such as `fixup_ppc_brcond14` and `fixup_ppc_brcond14abs`.
- The file is organized by mnemonic families:
  - Condition register bit aliases: `cr0`..`cr7`, `lt/gt/eq/so/un`, forms like `btlr 4*crN+eq`.
  - Branch aliases: `bt/bf/beq/bne/blt/bge/bgt/ble/...`, including absolute (`...a`), link (`...l`), LR/CTR forms, and prediction suffixes `+` / `-`.
  - Synonym coverage: `bnl` -> `bge`, `bng` -> `ble`, `bso` -> `bun`, `bns` -> `bnu`, etc.
  - Condition-register logical aliases: `crset`, `crclr`, `crmove`, `crnot`.
  - Arithmetic/compare aliases: `subi/subis/subic`, `cmp{d,w}{,i}`, `cmpl{d,w}{,i}` with optional omitted CR field.
  - Trap aliases: signed/unsigned, word/doubleword, immediate/register forms, plus synonyms like `twle`, `tdnl`, `trap`.
  - Rotate/shift aliases: `extldi/extrdi/insrdi`, `rotldi/rotrdi`, `sldi/srdi`, `clrldi/clrrdi`, and 32-bit `extlwi/extrwi/inslwi/insrwi/slwi/srwi/...`.
  - SPR aliases: `mfxer/mtxer`, `mflr/mtlr`, `mfctr/mtctr`, `mfsprg/mtsprg`, `mfpid/mtpid`, `mfvrsave/mtvrsave`, etc.
  - Misc/processor-specific instructions: `nop/xnop/li/lis/la/mr/not/mtcr`, Altivec data-stream ops (`dss`, `dst*`), `rfid`, caching-inhibited loads/stores, `attn`, copy-paste facility (`copy`, `paste.`).

Dependencies and integration role:
- Depends on LLVM MC’s PowerPC assembler/parser, alias resolution, instruction encoder, endian-specific byte emission, and fixup generation.
- Depends on `FileCheck` string matching for exact encoding bytes and fixup text.
- Acts as a front-end assembler conformance test: it protects user-facing mnemonic spellings and operand shorthand, not just raw opcode encoding.

Risks and fragility:
- Very broad but highly literal: small formatting or diagnostic-output changes in `llvm-mc --show-encoding` can break unrelated checks.
- Duplicate synonym coverage increases maintenance cost; one encoding rule change may require updating many lines.
- This file mostly validates successful lowering, not semantic execution, disassembly round-trips, or error cases.
- Coverage is dense but manual; omissions or inconsistencies across synonym families are easy to introduce.

Study notes:
- Treat this as a map of PPC extended mnemonic normalization: each source mnemonic’s checked line reveals the canonical lowered opcode/form.
- The `BE` vs `LE` checks show the same 32-bit instruction word emitted with reversed byte order, useful for understanding LLVM MC output format.
- Branch sections are especially valuable for learning BO/BI field conventions: plain, absolute, link, LR/CTR, and branch prediction variants are all encoded here through alias spellings.
- The `PR47259` cases indicate prior parser/alias bugs around `mfsprg`/`mtsprg` operand handling; those lines are targeted regression tests rather than general coverage.
