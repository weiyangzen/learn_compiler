# Research: sources/llvm-project/llvm/lib/ToolDrivers/llvm-lib/CMakeLists.txt

Source group: `group-006641-4eeb1a50cde8`
Grouped report: `Docs/researches/groups/group-006641-4eeb1a50cde8_research.md`

## `sources/llvm-project/llvm/lib/ToolDrivers/llvm-lib/CMakeLists.txt`
- Purpose: build recipe for the `LLVMLibDriver` component.
- Important configuration: `LLVM_LINK_COMPONENTS` baseline, TableGen for `Options.inc`, `LibOptionsTableGen`, component library from `LibDriver.cpp`, `intrinsics_gen` dependency, link set includes `TargetParser`.
- Dependencies: LLVM option/object/bitcode/archive infrastructure.
- Integration role: packages the `lib.exe`-compatible driver for reuse by `llvm-lib` and `lld-link /lib`.
- Risks: option parser generation is required at build time; component links both `BitReader` and `Object` because it accepts bitcode and object/archive inputs.
- Study notes: unlike the dlltool build, this target explicitly depends on `intrinsics_gen`, though the source shown here does not use intrinsics directly.
