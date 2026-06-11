# Research: sources/llvm-project/llvm/test/tools/llvm-lipo/Inputs/armv7-slice-big.yaml

Source group: `group-007003-966ce0bcd79e`
Grouped report: `Docs/researches/groups/group-007003-966ce0bcd79e_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-lipo/Inputs/armv7-slice-big.yaml`
Purpose: large, realistic armv7 executable slice used to stress `llvm-lipo` on bigger Mach-O payloads. Important content includes many load commands, Objective-C/class/string sections, dyld rebase/bind/lazy-bind opcodes, export trie entries (`main`, `MNMain`), many symbol-table records, and code-signing metadata. Dependencies are full Mach-O loader structures and universal-binary tooling. Integration role: format-heavy fixture for listing/detail operations where small toy slices are insufficient. Risk/study note: high complexity raises maintenance cost but gives strong coverage of large 32-bit iOS executables.
