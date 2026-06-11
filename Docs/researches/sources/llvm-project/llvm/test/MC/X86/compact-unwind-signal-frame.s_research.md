# Research: sources/llvm-project/llvm/test/MC/X86/compact-unwind-signal-frame.s

Source group: `group-006983-39f8604b52ff`
Grouped report: `Docs/researches/groups/group-006983-39f8604b52ff_research.md`

## `sources/llvm-project/llvm/test/MC/X86/compact-unwind-signal-frame.s`
Purpose: verify `.cfi_signal_frame` forces DWARF-mode unwind encoding instead of compact unwind. Important symbols/config: one tiny function with `.cfi_signal_frame`, expected compact encoding `0x04000000`, and CIE augmentation `"zRS"`. Integration role: ties assembler CFI parsing to Mach-O unwind-section synthesis; risk/study note: useful study case for how signal-frame semantics surface in emitted metadata.
