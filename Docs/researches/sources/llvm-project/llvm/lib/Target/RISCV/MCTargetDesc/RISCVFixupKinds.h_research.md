# Research: sources/llvm-project/llvm/lib/Target/RISCV/MCTargetDesc/RISCVFixupKinds.h

Source group: `group-006561-6774a3f0944b`
Grouped report: `Docs/researches/groups/group-006561-6774a3f0944b_research.md`

## `sources/llvm-project/llvm/lib/Target/RISCV/MCTargetDesc/RISCVFixupKinds.h`
Defines the target-specific fixup enum consumed by the code emitter, asm backend, and object writers. It covers standard hi/lo/pcrel/jal/branch/compressed call paths plus Qualcomm (`qc_*`) and Andes (`nds_branch_10`) vendor fixups, with `fixup_riscv_invalid` as the sentinel and `NumTargetFixupKinds` derived from it. Integration role is foundational ABI/tooling plumbing: fixup numbers must remain stable wherever TableGen/generated encodings, relocation mapping, and backend application logic meet. Primary risk is cross-file synchronization; adding a fixup requires matching support in emitter/backend/object-writer paths.
