# Research: sources/llvm-project/llvm/lib/Target/PowerPC/PPCTOCRegDeps.cpp

Source group: `group-006557-bf1fc6c4b3a6`
Grouped report: `Docs/researches/groups/group-006557-bf1fc6c4b3a6_research.md`

## `sources/llvm-project/llvm/lib/Target/PowerPC/PPCTOCRegDeps.cpp`
- Purpose: late machine pass that adds implicit TOC-register uses to `@toc@l` consumers to work around a linker optimization bug.
- Important symbols/config: `hasTOCLoReloc` detects explicit low-TOC opcodes (`LDtocL`, `ADDItocL8`, `LWZtocL`) or any operand flagged `PPCII::MO_TOC_LO`; `processBlock` appends an implicit use of `r2`/`x2`.
- Dependencies/integration: depends on PPC opcodes and target flags; enabled from `PPCTargetMachine` with `enable-ppc-extra-toc-reg-deps` and intended for position-independent code paths.
- Risks/study notes: this encodes ABI/linker bug compatibility, not architectural truth; removing it without linker-side guarantees can produce misoptimized TOC sequences across calls or TOC-pointer reloads.
