# Research: sources/llvm-project/llvm/test/tools/llvm-gsymutil/X86/macho-invalid-section-offset.yaml

Source group: `group-007003-966ce0bcd79e`
Grouped report: `Docs/researches/groups/group-007003-966ce0bcd79e_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-gsymutil/X86/macho-invalid-section-offset.yaml`
Purpose: negative test proving `llvm-gsymutil --convert` does not crash on a malformed Mach-O symbol whose `n_sect` indexes a non-existent section. The key assertion is only `Loaded 0 functions from symbol table.`, so the behavior under test is graceful rejection rather than successful conversion. Dependencies are `yaml2obj`, Mach-O symbol-table parsing, and `FileCheck`. Integration role: hardens the symbol ingestion path against corrupt binary metadata. Risk/study note: because it checks only the absence of loaded functions, it leaves precise diagnostic quality mostly unspecified.
