# Research: sources/llvm-project/llvm/tools/llvm-lipo/llvm-lipo.cpp

Source group: `group-007205-f658d4158197`
Grouped report: `Docs/researches/groups/group-007205-f658d4158197_research.md`

## `sources/llvm-project/llvm/tools/llvm-lipo/llvm-lipo.cpp`
- Purpose: manipulates Mach-O universal binaries and compatible thin inputs: inspect, verify, thin, extract, remove, create, replace.
- Important symbols/config: `LipoAction`, `InputFile`, `Config`, parser `parseLipoOptions`, binary loader `readInputBinaries`, slice constructors, `buildSlices`, `checkArchDuplicates`, `updateAlignments`, per-action entrypoints.
- Dependencies: generated `LipoOpts.inc`, `Binary`/`Archive`/`MachOObjectFile`/`MachOUniversalBinary`/`IRObjectFile`, `Slice` and `writeUniversalBinary`, Mach-O architecture helpers.
- Integration role: normalizes CLI into `Config`, converts each input to one or more `Slice`s, applies arch filtering/replacement/alignment policy, then writes either copied thin payloads or new fat binaries.
- Risks: many paths are `[[noreturn]]` and exit directly, making library reuse unlikely; architecture validation for `-arch` on thin files compares only CPU type for cctools compatibility; ownership of extracted objects/archives is explicitly retained to keep slices valid.
- Study notes: `buildSlices` is the central abstraction boundary; `thinSlice` copies raw bytes directly, whereas `extract/remove/replace/create` rebuild universal binaries from `Slice`s.
