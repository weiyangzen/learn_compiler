# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/SkylakeServer/resources-x87.s

Source group: `group-007154-a144bd00c9c5`
Grouped report: `Docs/researches/groups/group-007154-a144bd00c9c5_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/SkylakeServer/resources-x87.s`

- Purpose: x87 FPU and x87/FXSAVE state-management regression coverage for llvm-mca on Skylake Server. It spans stack-register arithmetic, transcendental ops, comparisons, control-word/env save/restore, integer conversions, and FXSAVE/FXRSTOR-family state transitions.
- Important visible configuration: all checks are under the same SKX instruction-table run, and nearly every instruction is marked `HasSideEffects (U)`, which matches the stateful nature of x87 stack/FPU operations. The file includes both simple stack ops (`fadd`, `fucom`, `fld1`) and very heavy environment/state ops (`fldenv`, `fnstenv`, `fxrstor`), plus divider pressure for `fsqrt`.
- Dependencies/integration role: this is specialized coverage for a difficult scheduler/modeling area where implicit stack effects, wait semantics, and state save/restore behavior matter. It also validates llvm-mca’s printed canonical forms for x87 mnemonics.
- Risks/study notes: canonicalization is non-trivial here. Visible examples include `fwait` printing as `wait`, and `fsave` behavior surfacing as separate checked lines around `wait`/`fnsave`, which makes the output easy to misread if you only scan mnemonics. Many transcendental ops use `100`-cycle placeholder-like latencies, so the primary value is regression locking, not precise performance guidance.
