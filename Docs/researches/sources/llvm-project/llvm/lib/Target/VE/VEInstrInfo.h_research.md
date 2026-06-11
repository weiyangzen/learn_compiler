# Research: sources/llvm-project/llvm/lib/Target/VE/VEInstrInfo.h

Source group: `group-006600-51f3a0cb113d`
Grouped report: `Docs/researches/groups/group-006600-51f3a0cb113d_research.md`

## `sources/llvm-project/llvm/lib/Target/VE/VEInstrInfo.h`

Declares the VE target’s `VEInstrInfo` interface and a small target-specific instruction-flag namespace used by generated instruction records.

- Important symbols:
  - `namespace VEII`: defines per-instruction TSFlags bits:
    - `VE_Vector`: marks vector instructions.
    - `VE_VLInUse`: marks instructions carrying vector-length information.
    - `VE_VLShift` / `VE_VLMask` and macros `HAS_VLINDEX`, `GET_VLINDEX`: extract the operand index holding VL metadata from packed flags.
  - `class VEInstrInfo : public VEGenInstrInfo`:
    - owns `const VERegisterInfo RI`.
    - exposes overrides for branch analysis/modification, physical register copy, stack spill/reload detection and emission, immediate folding, global base register retrieval, and post-RA pseudo expansion.
    - declares helper entry points `expandExtendStackPseudo` and `expandGetStackTopPseudo`.

- Dependencies and configuration:
  - Includes `VERegisterInfo.h` and LLVM `TargetInstrInfo.h`.
  - Includes generated `VEGenInstrInfo.inc`, so the class extends TableGen-generated opcode/instruction metadata.
  - Forward-declares `VESubtarget`; constructor requires it to initialize the generated base.

- Integration role:
  - This header is the contract between LLVM generic codegen and VE’s concrete instruction semantics.
  - The `VEII` TSFlags definitions must match `VEInstrFormats.td` consumers/producers, because generated MC/instruction descriptors will expose these bits to later passes.

- Risks / edge cases visible here:
  - `VEII` comments mention the VL index encoding must match TableGen definitions; any mismatch would silently corrupt vector-length operand interpretation.
  - The public API exposes target behavior at several pipeline stages; incorrect override behavior in the `.cpp` will affect register allocation, CFG simplification, and pseudo lowering broadly.

- Study notes:
  - This file is small but important for orientation: it tells you which VE behaviors are custom in C++ rather than purely declarative in TableGen.
  - The TSFlags helpers are a good anchor when following vector instruction handling in generated descriptors or later MIR passes.
