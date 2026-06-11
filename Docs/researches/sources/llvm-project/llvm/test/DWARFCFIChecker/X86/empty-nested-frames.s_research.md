# Research: sources/llvm-project/llvm/test/DWARFCFIChecker/X86/empty-nested-frames.s

Source group: `group-006706-8cd5d286ab16`
Grouped report: `Docs/researches/groups/group-006706-8cd5d286ab16_research.md`

## `sources/llvm-project/llvm/test/DWARFCFIChecker/X86/empty-nested-frames.s`
Tests that nested `.cfi_startproc` / `.cfi_endproc` pairs in pushed sections can validate without diagnostics even when frames are essentially empty. The visible TODO notes current reliance on `--allow-empty`, so empty-output handling is still incomplete.
