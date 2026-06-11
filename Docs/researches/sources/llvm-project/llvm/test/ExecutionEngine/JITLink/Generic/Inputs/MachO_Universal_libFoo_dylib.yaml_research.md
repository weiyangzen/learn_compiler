# Research: sources/llvm-project/llvm/test/ExecutionEngine/JITLink/Generic/Inputs/MachO_Universal_libFoo_dylib.yaml

Source group: `group-006709-0d2cc331ab28`
Grouped report: `Docs/researches/groups/group-006709-0d2cc331ab28_research.md`

## `sources/llvm-project/llvm/test/ExecutionEngine/JITLink/Generic/Inputs/MachO_Universal_libFoo_dylib.yaml`
Purpose: reusable fat Mach-O dylib fixture with x86-64 and arm64e slices, each exporting `_foo`. Important configuration is the fat header plus two fully described Mach-O slices and export tries; integration is with tests that need deterministic universal-library selection behavior.
