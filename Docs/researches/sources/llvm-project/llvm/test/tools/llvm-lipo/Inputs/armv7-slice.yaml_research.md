# Research: sources/llvm-project/llvm/test/tools/llvm-lipo/Inputs/armv7-slice.yaml

Source group: `group-007003-966ce0bcd79e`
Grouped report: `Docs/researches/groups/group-007003-966ce0bcd79e_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-lipo/Inputs/armv7-slice.yaml`
Purpose: small armv7 Mach-O slice with one text section and one exported `_main`. Important fields are the 32-bit `LC_SEGMENT`, iPhoneOS min version, and minimal symtab/dysymtab. Integration role: baseline armv7 slice for universal/fat-binary combinations. Risk/study note: intentionally narrow; it mainly covers architecture tagging and simple slice extraction/reporting.
