# Research: sources/llvm-project/llvm/lib/Target/RISCV/RISCVInstrInfoZb.td

Source group: `group-006571-637a70b70959`
Grouped report: `Docs/researches/groups/group-006571-637a70b70959_research.md`

## `sources/llvm-project/llvm/lib/Target/RISCV/RISCVInstrInfoZb.td`
- Purpose: central TableGen file for scalar bitmanip and related crypto-adjacent `Zb*` instructions (`Zba/Zbb/Zbc/Zbs/Zbk*`), plus a large body of selection/peephole patterns.
- Important symbols/configuration: many custom SDNodes (`riscv_shl_add`, `riscv_rolw`, `riscv_brev8`, `riscv_zip`, etc.); immediate transforms (`BCLRXForm`, `SingleBitSetMaskToIndex`); pattern leaves for multi-bit mask decompositions; instruction defs for arithmetic/rotate/bit-set/count/pack/xperm/clmul families; pseudo aliases like `zext.w`, immediate aliases for `ror/bset/bclr/binv/bext`.
- Dependencies: heavily coupled to generic DAG combines and RISCV helper patterns (`PatGpr*`, `ComplexPattern`, GISel equivalents, scheduler classes, `HasStdExt*` predicates).
- Integration role: this file is a major selection engine, not just an encoding list. It teaches LLVM how to recognize many algebraic forms and turn them into Zb instructions, sometimes via multi-instruction synthesized sequences.
- Risks: pattern density is high; correctness depends on subtle guards (`N->hasOneUse()`, `!isInt<12>`, `binop_allwusers`, RV32/RV64 distinctions). Small predicate changes can alter canonicalization broadly.
- Study notes: separate “instruction inventory” from “pattern library.” The bottom half is where most backend cleverness lives, especially mask decomposition and `Zba` address/arithmetic combines.
