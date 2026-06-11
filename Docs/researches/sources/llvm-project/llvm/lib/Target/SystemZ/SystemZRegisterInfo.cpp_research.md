# Research: sources/llvm-project/llvm/lib/Target/SystemZ/SystemZRegisterInfo.cpp

Source group: `group-006595-0a904b268f08`
Grouped report: `Docs/researches/groups/group-006595-0a904b268f08_research.md`

## `sources/llvm-project/llvm/lib/Target/SystemZ/SystemZRegisterInfo.cpp`

- Purpose: implements SystemZ register-allocation, calling-convention, reserved-register, frame-index elimination, and copy-coalescing behavior on top of generated register metadata.
- Important symbols/configuration: helper `getRC32` classifies ambiguous `GRX32` operands into low/high 32-bit subclasses; `addHints` reorders hints while preserving copy hints; `getRegAllocationHints` biases allocation for two-address ops, `LOCRMux`/`SELRMux`, and some `CHIMux`/`CFIMux` patterns; calling-convention helpers dispatch through `SystemZCallingConventionRegisters`; `eliminateFrameIndex` rewrites FI operands with range-aware opcode substitution or scratch-register anchor generation; `shouldCoalesce` guards risky GR128 subreg coalescing.
- Dependencies: `SystemZInstrInfo`, `SystemZSubtarget`, generated `SystemZGenRegisterInfo.inc`, `VirtRegMap`, `LiveIntervals`, `MachineRegisterInfo`, `TargetFrameLowering`, `DIExpression`, and many backend-specific opcode/register-class helpers (`getOpcodeForOffset`, `loadImmediate`, `SystemZII::HasIndex`).
- Integration role: central policy layer between generic LLVM codegen and SystemZ ABI/register constraints. It mediates ELF vs XPLINK callee-saved masks, register reservation, stack/frame addressing materialization, and RA heuristics needed for SystemZ’s split 32-bit register halves and paired 128-bit registers.
- Risks: several paths are subtle. Hinting for `LOCRMux`/`SELRMux` intentionally constrains RA to avoid later jump-sequence expansion; that can trade spills for code shape. `eliminateFrameIndex` must keep offsets legal across multiple addressing forms and preserve debug info. `shouldCoalesce` uses heuristic limits on GR128 interference; tuning errors can cause register pressure explosions or missed optimizations.
- Study notes: this is one of the more behavior-heavy backend files. Focus first on `getRegAllocationHints`, then `eliminateFrameIndex`, then `shouldCoalesce`; those functions explain most target-specific RA pain points.
