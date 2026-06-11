# Research: sources/llvm-project/llvm/tools/llc/llc.cpp

Source group: `group-007197-769ccc9c4249`
Grouped report: `Docs/researches/groups/group-007197-769ccc9c4249_research.md`

## `sources/llvm-project/llvm/tools/llc/llc.cpp`
`llc` is the native-code driver for LLVM IR/MIR, wiring CLI parsing, target initialization, diagnostics, output selection, verification, and pass-pipeline execution. Key control points are `compileModule`, `GetOutputStream`, `setPGOOptions`, legacy-vs-new-PM selection (`EnableNewPassManager`, `PassPipeline`), and MIR-only custom pass execution via `-run-pass`; it depends on codegen command flags, `TargetMachine`, `MIRParser`, remark streaming, and pass plugins. Integration role is “front door” for backend compilation, including target option canonicalization, DWARF/object emission, plugin pre-codegen callbacks, and `compile-twice` determinism checking; notable risks are many mode interactions (`mir` vs `ir`, pass manager split, binutils parsing, relax-all/filetype mismatch) and several `TODO`/duplication comments around plugin handling.
