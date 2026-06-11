# Research: sources/llvm-project/llvm/lib/Target/X86/X86InstrTBM.td

Source group: `group-006625-4f40bb393092`
Grouped report: `Docs/researches/groups/group-006625-4f40bb393092_research.md`

## `sources/llvm-project/llvm/lib/Target/X86/X86InstrTBM.td`
- Purpose: defines AMD TBM bit-manipulation instructions and combines them with selection patterns that recognize source-level bit tricks.
- Important symbols/config: `tbm_bextri` generates `BEXTRI32/64`; `tbm_binary_rm`/`tbm_binary_intr` generate unary-like instructions such as `BLCFILL`, `BLCI`, `BLCIC`, `BLCMSK`, `BLCS`, `BLSFILL`, `BLSIC`, `T1MSKC`, `TZMSK`. Top-level gating is `Predicates = [HasTBM]` with `Defs = [EFLAGS]`.
- Dependencies: uses XOP encoding helpers (`XOP`, `XOPA`, `XOP9`), generic templates (`I`, `Ii32`), load fragments (`loadi32`, `loadi64`), and custom pattern operators like `X86bextri`, `BEXTRMaskXForm`, `and_flag_nocf`.
- Integration role: beyond defining encodings, the file teaches instruction selection how to map canonical arithmetic/bitwise idioms to TBM instructions, including flag-producing forms. This is where backend profitability for TBM mostly lives.
- Risks: several comments note missing load-form patterns; current pattern coverage is register-heavy. Since many rules depend on exact DAG shapes (`add src, 1`, `not`, `sub -2, src`), upstream canonicalization changes can silently affect matching quality.
- Study notes: the second half is more important than the first for optimization behavior. The repeated flag and non-flag patterns show how LLVM preserves flag-sensitive instruction selection.
