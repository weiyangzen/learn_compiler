# Research: sources/llvm-project/llvm/lib/Target/Mips/MCTargetDesc/MipsELFStreamer.cpp

Source group: `group-006529-d6b735219a11`
Grouped report: `Docs/researches/groups/group-006529-d6b735219a11_research.md`

## `sources/llvm-project/llvm/lib/Target/Mips/MCTargetDesc/MipsELFStreamer.cpp`
- Defines `MipsELFStreamer`, a custom `MCELFStreamer` that tracks used registers and labels requiring microMIPS marking.
- Constructor creates a `MipsRegInfoRecord` and stores it in `MipsOptionRecords`; `emitInstruction()` forwards to base emission, records physical register usage from operands, then calls `createPendingLabelRelocs()`.
- `createPendingLabelRelocs()` marks pending labels with `ELF::STO_MIPS_MICROMIPS` when the target streamer says microMIPS is enabled. Labels are cleared on section switches and raw value/int emission to avoid mis-marking data labels.
- CFI label emission is overridden so frame labels are emitted but not accidentally recorded for microMIPS marking.
- Integration role: this class stitches together object emission, ELF symbol marking, and `.reginfo`/`.MIPS.options` tracking.
- Risk: correctness depends on the delayed-label queue being cleared at all non-instruction emission sites; missing one would incorrectly mark symbols as microMIPS code.
- Study note: this file is the control point for ELF symbol `st_other` microMIPS tagging.
