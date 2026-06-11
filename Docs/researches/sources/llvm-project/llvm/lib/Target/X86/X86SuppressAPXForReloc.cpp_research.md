# Research: sources/llvm-project/llvm/lib/Target/X86/X86SuppressAPXForReloc.cpp

Source group: `group-006635-4a0c02457d2a`
Grouped report: `Docs/researches/groups/group-006635-4a0c02457d2a_research.md`

## `sources/llvm-project/llvm/lib/Target/X86/X86SuppressAPXForReloc.cpp`
- Purpose: machine-function pass that suppresses APX-specific encoding features on relocation-bearing instructions to preserve compatibility with older ELF x86-64 linkers lacking APX relocation support.
- Important symbols/configuration:
  - User-facing knob `x86-enable-apx-for-relocation` disables the pass behavior when set.
  - `X86SuppressAPXForRelocationLegacy` plus `X86SuppressAPXForRelocationPass::run` expose legacy/new PM entry points.
  - `suppressEGPRRegClass` and `suppressEGPRRegClassInRegAndUses` constrain vregs to non-`REX2` classes, including PHI result propagation.
  - `handleInstructionWithEGPR` scans relocation-using memory ops and constrains selected operands when target flags are `MO_GOTTPOFF` or `MO_GOTPCREL`.
  - `handleNDDOrNFInstructions` rewrites specific APX NDD/NF opcodes back to non-APX forms, often inserting `COPY`s into `GR64_NOREX2RegClass`.
- Dependencies:
  - Requires X86 target flags/opcode metadata (`X86II::getMemoryOperandNo`, `getOperandBias`, `MO_*` flags).
  - Uses `X86RegisterInfo::constrainRegClassToNonRex2` to eliminate EGPR usage.
  - Depends on subtarget feature bits `hasEGPR`, `hasNDD`, `hasNF`.
- Integration role:
  - Inserted in `X86PassConfig::addPreRegAlloc`, before SLH and before final emission, so later MIR passes and RA operate on constrained register classes / rewritten instructions.
  - Preserves CFG analyses only; behavior is local MIR mutation.
- Risks:
  - Opcode coverage is whitelist-style and selective; unsupported APX instructions with relocations may slip through.
  - PHI-only use propagation may miss other forms where EGPR reappears after later transformations.
  - `llvm_unreachable`/asserts assume some APX+relocation combinations should never survive to this pass.
- Study notes:
  - The main distinction is between two mitigation styles: constraining register classes for EGPR cases and structurally rewriting NDD/NF instructions back to classic encodings.
  - The relocation trigger is operand target flags, not symbol kind at a higher level.
