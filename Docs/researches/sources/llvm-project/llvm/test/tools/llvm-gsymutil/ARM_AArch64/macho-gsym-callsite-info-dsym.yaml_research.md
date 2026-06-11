# Research: sources/llvm-project/llvm/test/tools/llvm-gsymutil/ARM_AArch64/macho-gsym-callsite-info-dsym.yaml

Source group: `group-007002-7091222c7ebe`
Grouped report: `Docs/researches/groups/group-007002-7091222c7ebe_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-gsymutil/ARM_AArch64/macho-gsym-callsite-info-dsym.yaml`
Purpose: reconstructs an arm64 dSYM Mach-O and verifies that `llvm-gsymutil` can inject YAML-supplied callsite metadata into the produced GSYM, then dump it back with stable line and callsite output. Important symbols are the `callsites.yaml` function entry for `func_mainBin_dec_call_everything`, the Mach-O `NameList`/`StringTable` entries for callee symbols and globals, and DWARF `DW_TAG_call_site`/subprogram metadata plus the line table covering the call sequence. Dependencies are `split-file`, `yaml2obj`, `llvm-gsymutil`, and `FileCheck`; integration-wise this checks callsite attachment against a dSYM-style debug container rather than a runnable executable. Study notes: the checks are keyed by relative return offsets, so correctness depends on stable instruction layout and on `llvm-gsymutil` preserving callsite ordering.
