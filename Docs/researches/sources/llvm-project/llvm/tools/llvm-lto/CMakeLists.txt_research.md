# Research: sources/llvm-project/llvm/tools/llvm-lto/CMakeLists.txt

Source group: `group-007205-f658d4158197`
Grouped report: `Docs/researches/groups/group-007205-f658d4158197_research.md`

## `sources/llvm-project/llvm/tools/llvm-lto/CMakeLists.txt`
- Purpose: build recipe for `llvm-lto`.
- Important symbols/config: links all target info/codegen/parser components plus `BitReader`, `BitWriter`, `CodeGen`, `Core`, `IRReader`, `IPO`, `LTO`, `MC`, `Object`, `Support`, `TargetParser`; depends on `intrinsics_gen`.
- Dependencies: legacy LTO and ThinLTO support require a broad link surface.
- Integration role: produces the standalone LTO test/driver executable.
- Risks: broad component list means link dependencies can be brittle across subsystem refactors.
- Study notes: presence of both `LTO` and `IPO` matches the file’s dual role: legacy full LTO plus ThinLTO stage testing.
