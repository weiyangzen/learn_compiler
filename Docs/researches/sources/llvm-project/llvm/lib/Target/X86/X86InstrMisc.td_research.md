# Research: sources/llvm-project/llvm/lib/Target/X86/X86InstrMisc.td

Source group: `group-006624-aad0781c88fd`
Grouped report: `Docs/researches/groups/group-006624-aad0781c88fd_research.md`

## `sources/llvm-project/llvm/lib/Target/X86/X86InstrMisc.td`
- Purpose: large catch-all instruction definition file for core scalar ISA, prefixes, stack/string ops, atomics, system instructions, and many post-SSE architectural extensions.
- Important symbols/configuration:
  - Core ISA surface: `NOOP*`, `ENTER`, `LEAVE*`, push/pop families, `RDFLAGS*`/`WRFLAGS*` pseudos, `POPF/PUSHF`, `POPA/PUSHA`, `BSWAP*`, `BSF/BSR`, string ops (`MOVS*`, `STOS*`, `SCAS*`, `CMPS*`, `LODS*`, `INS*`, `OUTS*`), `MOV*` register/immediate/memory families.
  - Atomic/RMW definitions: `ATOMIC_SWAP` multiclass for `XCHG*rm`, standalone `XCHG*rr`, `XADD*`, `CMPXCHG*`, `CMPXCHG8B`, `CMPXCHG16B`, and `LOCK_PREFIX`.
  - Bit-test family: `BT`, `BTC`, `BTR`, `BTS` with comments explaining why some memory+register forms are disassembly-only or avoided for performance/semantic oddities.
  - Feature blocks for many extensions: `MOVBE`, `RDRAND`, `RDSEED`, `LZCNT`, `TZCNT`, BMI/BMI2 (`BLS*`, `BEXTR`, `BZHI`, `PDEP`, `PEXT`), LWP, MWAITX, WAITPKG, MOVDIRI, MOVDIR64B, ENQCMD/S, CLZERO, HRESET, SERIALIZE, TSXLDTRK, UINTR, PREFETCHI, CMPCCXADD, CLFLUSHOPT/CLWB/CLDEMOTE, MOVRS.
  - APX/EGPR-aware duplication is visible in many `*_EVEX` and `*_NF` families.
- Dependencies: almost every infrastructure layer in this subset: operand classes, predicates, instruction-format templates, scheduler classes, SelectionDAG nodes/intrinsics, and assembler aliases.
- Integration role: this is a major portion of the generated opcode universe used by instruction selection, assembler/disassembler, scheduling, MC encoding, and post-RA transforms.
- Risks:
  - The file mixes codegen-visible ops, disassembly-only encodings, aliases, pseudos, and feature-promoted duplicates; reading it as a flat opcode list is misleading.
  - Implicit `Uses`/`Defs` are critical for system instructions and string ops; wrong modeling would break liveness or flag behavior.
  - Comments flag real semantic traps: `BT` mem+reg indexing semantics, `BSWAP16r_BAD` undefined behavior, and EVEX-promoted forms selected preferentially for RA.
- Study notes: study in blocks keyed by `let Predicates` or comments, not linearly. For any family, note whether the definition is legacy, EVEX-promoted, `_NF`, `DisassembleOnly`, or pseudo before assuming codegen behavior.
