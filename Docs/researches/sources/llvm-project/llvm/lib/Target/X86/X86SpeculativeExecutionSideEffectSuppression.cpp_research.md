# Research: sources/llvm-project/llvm/lib/Target/X86/X86SpeculativeExecutionSideEffectSuppression.cpp

Source group: `group-006634-8dfdd28506f1`
Grouped report: `Docs/researches/groups/group-006634-8dfdd28506f1_research.md`

## `sources/llvm-project/llvm/lib/Target/X86/X86SpeculativeExecutionSideEffectSuppression.cpp`
Purpose: machine-function pass implementing X86 speculative-execution side-effect suppression by inserting `LFENCE` instructions before sensitive memory operations and/or branch terminator groups.

Important symbols/configuration: hidden flags control behavior:
- `x86-seses-enable-without-lvi-cfi`
- `x86-seses-one-lfence-per-bb`
- `x86-seses-only-lfence-non-const`
- `x86-seses-omit-branch-lfences`
`hasConstantAddressingMode` treats any used register other than `RIP` as non-constant, which intentionally makes JCCs non-constant because they use `EFLAGS`. `runX86SpeculativeExecutionSideEffectSuppression` enables the pass if explicitly requested, if LVI load hardening is active at `-O0`, or if the subtarget feature is enabled. It tracks `PrevInstIsLFENCE` to avoid duplicates and inserts before the first terminator in a branch group to preserve assumptions made by branch analysis. Both legacy and new-pass-manager wrappers are provided.

Dependencies/integration: uses `X86InstrInfo`, `X86Subtarget`, `MachineFunctionPass`, `MachineInstrBuilder`, pass registration macros, and target opt-level/subtarget feature queries. This is a backend mitigation pass, intended to complement `-mlvi-cfi`.

Risks: the pass is intentionally blunt. `mayLoadOrStore()` covers all non-terminator memory ops, so code-size/performance impact can be large. `OneLFENCEPerBasicBlock` is a strong tradeoff knob: once a fence is inserted for a memory op, later branch fencing in the same block may be skipped entirely. The branch “constant addressing” heuristic is register-use based, not semantic-address analysis.

Study notes: the algorithm is simple but subtle around terminators: it discovers the need for a fence while scanning later branches, but inserts before `FirstTerminator` to preserve the “terminators are grouped” invariant expected elsewhere in the X86 backend.
