# Research: sources/llvm-project/llvm/test/MC/AArch64/arm64-compact-unwind-signal-frame.s

Source group: `group-006744-39a9a56cdbbc`
Grouped report: `Docs/researches/groups/group-006744-39a9a56cdbbc_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/arm64-compact-unwind-signal-frame.s`
- Purpose: verifies that `.cfi_signal_frame` forces DWARF-mode compact unwind and emits a signal-frame CIE augmentation.
- Important symbols/configuration: two globals `_f` and `_g`; `_f` uses `.cfi_signal_frame`, `_g` is ordinary. `RUN` inspects both unwind info and DWARF frames.
- Dependencies/integration role: ties assembler CFI directives to Mach-O compact unwind mode selection and DWARF CIE augmentation string generation (`"zRS"`).
- Risks: narrow positive-path test; does not probe mixed complex frame states beyond signal-vs-nonsignal.
- Study notes: good minimal reference for why signal handlers cannot use ARM64 compact unwind encodings.
