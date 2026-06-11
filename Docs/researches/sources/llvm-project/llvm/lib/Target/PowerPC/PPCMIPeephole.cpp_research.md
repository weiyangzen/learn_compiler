# Research: sources/llvm-project/llvm/lib/Target/PowerPC/PPCMIPeephole.cpp

Source group: `group-006555-23b6f09740f9`
Grouped report: `Docs/researches/groups/group-006555-23b6f09740f9_research.md`

## `sources/llvm-project/llvm/lib/Target/PowerPC/PPCMIPeephole.cpp`
- Purpose: late `MachineFunctionPass` for PPC-specific MI cleanups after SSA-phase transforms and VSX swap removal; it performs both local peepholes and CFG-aware compare/TOC-save simplifications.
- Important symbols/config:
  - Hidden flags: fixed-point reg-reg to reg-imm conversion, sign/zero-extension elimination, conditional trap optimization.
  - Statistics cover TOC saves, ext-elimination, ADDI folding, rotate collapse, EXTSW+SLDI fusion, etc.
  - Core helpers: `simplifyCode`, `UpdateTOCSaves`, `eliminateRedundantTOCSaves`, `eliminateRedundantCompare`, `emitRLDICWhenLoweringJumpTables`, `combineSEXTAndSHL`, `convertUnprimedAccPHIs`.
  - Liveness hygiene: `RegsToUpdate`, `addRegToUpdate`, `addDummyDef`, and explicit `LiveVariables` recomputation are central to safe edits.
- Dependencies:
  - Requires `LiveVariables`, machine dom/postdom trees, block frequency info, `PPCInstrInfo`, `PPCFunctionInfo`, and register-class knowledge.
  - Uses target helpers like `convertToImmediateForm`, `combineRLWINM`, `isTOCSaveMI`, `isSignExtended`, `promoteInstr32To64ForElimEXTSW`.
- Integration role: cleans up selection/scheduling artifacts before RA-adjacent backend stages; also influences prologue behavior via `PPCFunctionInfo::setMustSaveTOC`.
- Risks:
  - Many transforms erase or retarget defs in SSA MI form; kill-flag/liveness maintenance is explicitly fragile.
  - Some optimizations assume unique uses (`hasOneNonDBGUse`) or single-def vregs.
  - Trap optimization deletes all following instructions in a block after unconditional trap insertion.
- Study notes:
  - Patterns include redundant splat/swap cleanup, zero-immediate folding to `r0`, zero-ext load + sign-ext merge, compare-merging across CFG edges, and extsw+shift collapse to `EXTSWSLI`.
  - Partial compare redundancy can move compare instructions into another predecessor and synthesize a CR `PHI`.
