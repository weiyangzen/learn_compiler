# Research: sources/llvm-project/llvm/lib/Target/Mips/MCTargetDesc/MipsOptionRecord.cpp

Source group: `group-006529-d6b735219a11`
Grouped report: `Docs/researches/groups/group-006529-d6b735219a11_research.md`

## `sources/llvm-project/llvm/lib/Target/Mips/MCTargetDesc/MipsOptionRecord.cpp`
- Implements emission and update of MIPS option/register-info records used in ELF objects.
- `EmitMipsOptionRecord()` emits either `.MIPS.options` `ODK_REGINFO` for N64 or legacy `.reginfo` for other ELF ABIs, with correct section types, flags, alignment, and record layout.
- `SetPhysRegUsed()` walks subregisters and accumulates usage masks into GPR/COP0/COP1/COP2/COP3 bitmasks based on register-class membership; MSA registers are treated as COP1/FPU usage.
- Integration role: feeds object-level register usage metadata from streamed instructions, via `MipsELFStreamer`.
- Risks: mask computation depends on register-class coverage being complete and subregister-inclusive; any class changes can skew emitted `.reginfo`/`.MIPS.options`.
- Study note: useful for understanding how final object files communicate architectural resource usage beyond relocations.
