# Research: sources/llvm-project/llvm/lib/Target/PowerPC/PPCVSXFMAMutate.cpp

Source group: `group-006558-33c65b9a3548`
Grouped report: `Docs/researches/groups/group-006558-33c65b9a3548_research.md`

## `sources/llvm-project/llvm/lib/Target/PowerPC/PPCVSXFMAMutate.cpp`
Defines a late machine pass that rewrites VSX FMA instruction forms to eliminate redundant copies by switching from default A-form FMAs to alternate M-form FMAs when operand liveness makes that profitable.

Important symbols/configuration:
- Hidden default-off toggle in practice: `DisableVSXFMAMutate` is initialized `true`, so the pass does nothing unless explicitly enabled.
- Main pass class: `PPCVSXFMAMutate : MachineFunctionPass`.
- Core routine: `processBlock`, which scans MBBs, finds candidate FMAs via `PPC::getAltVSXFMAOpcode`, checks live intervals, kills, copy provenance, and rewrites operands/opcode.
- Uses `LiveIntervals`, `SlotIndexes`, and `MachineRegisterInfo` to verify and repair liveness after mutation.

Dependencies:
- Requires `LiveIntervalsWrapperPass`, `SlotIndexesWrapperPass`, `MachineDominatorTreeWrapperPass`; preserves those analyses plus `MachineBlockFrequencyInfoWrapperPass`.
- Depends on PPC opcode metadata and alternate-opcode mapping from `PPC::getAltVSXFMAOpcode`.

Integration role:
- Runs after register coalescing on machine IR, targeting register-pressure/copy cleanup not handled earlier.
- Adjusts both machine instruction operands and live intervals, so it is a codegen-stage peephole/legalization optimization.

Risks:
- File comment explicitly says cross-basic-block intervals are not handled well; that is why mutation is disabled by default.
- The transformation assumes local patterns and skips many edge cases, especially multiple addend-copy users or tricky physreg liveness.
- Liveness repair is manual and delicate: interval removal/recreation, value-number trimming, and physreg regunit extension.

Study notes:
- The profitable pattern is “copy into addend register, then FMA kills a multiplicand”; the pass rebinds the result to the killed multiplicand register and deletes the copy.
- Read the long example comments; they describe the canonical before/after machine-IR shape more clearly than the code alone.
