# Research: sources/llvm-project/llvm/lib/Target/X86/X86InstrCompiler.td

Source group: `group-006621-ccd28b89b71d`
Grouped report: `Docs/researches/groups/group-006621-ccd28b89b71d_research.md`

## `sources/llvm-project/llvm/lib/Target/X86/X86InstrCompiler.td`

Purpose: large backend support file for compiler-only pseudos and instruction-selection patterns. It bridges generic DAG operations, ABI/runtime hooks, atomic lowering, tail calls, TLS, EH, stack adjustment, and many peephole-style instruction-selection rewrites into X86-specific machine instructions.

Important symbols/configuration:
- Pseudos for call frame manipulation (`ADJCALLSTACK*`), varargs (`VASTART_SAVE_XMM_REGS`, `VAARG_*`), dynamic/segmented/probed alloca, EH (`EH_RETURN*`, SjLj, `CATCHRET`, `CLEANUPRET`), Windows SEH metadata pseudos, KCFI, ASAN, and TLS operations.
- `MOV32r0`, `MOV32r1`, `MOV32r_1`, `MOV32ri64`, `MOV*ImmSExti8` are materialization pseudos used for code-size or rematerialization choices.
- `CMOVrr_PSEUDO` handles select lowering for types that lack direct machine support or need custom insertion.
- Lock/atomic families (`LOCK_*`, `LCMPXCHG*`, `LXADD`, release/atomic-load patterns) provide codegen-only read-modify-write lowering and map atomic DAG nodes to concrete X86 encodings.
- A large tail section implements DAG pattern tuning: zero/sign extension, truncation, parity/h-register tricks, LEA-friendly OR-as-ADD pseudos, immediate peepholes, shift-mask elimination, bit-test instruction formation, and EFLAGS-defining arithmetic pattern families.

Dependencies/integration:
- Deeply tied to custom X86 DAG nodes (`X86callseq_*`, `X86cmov`, `X86lock_*`, `X86tls*`, `X86SegAlloca`, `X86ProbedAlloca`, `X86call`, `X86tcret`, etc.).
- Consumes concrete instruction defs from arithmetic/shift/move files and exposes compiler-only pseudos that later passes or custom inserters expand.
- Integrates with ABI/runtime lowering paths: TLS, stack probing, Windows unwind info, segmented stacks, sanitizer/KCFI instrumentation, and tail-call lowering.

Risks:
- This file mixes many backend phases: instruction selection patterns, post-isel pseudos, custom inserter hooks, and MC-lowering placeholders. Changes can have wide, phase-specific effects.
- Several patterns rely on exact predicate partitioning (`NoNDD` vs `HasNDD`, `UseIncDec`, code model flags, PIC/static flags, calling-convention flags), so feature gating drift is a real maintenance hazard.
- Many rewrites are profitability hacks or encoding tricks; they are semantically correct only under documented assumptions such as implicit zero-extension, masked shift counts, or code-model guarantees.

Study notes:
- Read it in blocks: compiler pseudos first, then atomic/lock lowering, then general DAG peepholes.
- The `EFLAGSDefiningPats` multiclass is the main “bulk connector” from generic arithmetic DAG nodes into the arithmetic instruction families defined elsewhere.
- This file captures much of the backend’s policy rather than the ISA itself: code-size tradeoffs, calling-convention lowering, pseudo expansion points, and selection-time canonicalization.
