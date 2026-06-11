# Research: sources/llvm-project/llvm/lib/Target/RISCV/RISCVOptWInstrs.cpp

Source group: `group-006573-1a04bdb64304`
Grouped report: `Docs/researches/groups/group-006573-1a04bdb64304_research.md`

## `sources/llvm-project/llvm/lib/Target/RISCV/RISCVOptWInstrs.cpp`
- Purpose/integration: RV64 `MachineFunctionPass` that removes redundant `sext.w` patterns and canonicalizes `*W` vs non-`W` machine opcodes after instruction selection, preserving CFG.
- Key symbols/config: `RISCVOptWInstrs`, stats (`NumRemovedSExtW`, `NumTransformedToWInstrs`, `NumTransformedToNonWInstrs`), hidden flags `riscv-disable-sextw-removal` and `riscv-disable-strip-w-suffix`, plus `runOnMachineFunction()` gating on `ST.is64Bit()`.
- Core logic/deps: `hasAllNBitUsers()` walks MI SSA uses through a large opcode whitelist to prove only low bits are demanded; `isSignExtendingOpW()` and `isSignExtendedW()` prove values are already sign-extended, sometimes by rewriting “fixable” defs via `getWOp()`. Depends on `RISCVInstrInfo`, `RISCVSubtarget`, `MachineRegisterInfo`, vector helpers (`getRVVMCOpcode`, SEW/VL metadata), and `RISCVMachineFunctionInfo`/IR function return attributes for ABI-aware sign-extension reasoning.
- Risks/study notes: correctness is conservative and heavily table-driven; unknown opcodes, non-virtual regs, or multi-def instructions stop optimization. Replacing opcodes clears `NoSWrap`/`NoUWrap`/`IsExact`, so semantic flags are intentionally dropped. The TODO about “multiple interdependent transformations” marks an explicit analysis limitation.
