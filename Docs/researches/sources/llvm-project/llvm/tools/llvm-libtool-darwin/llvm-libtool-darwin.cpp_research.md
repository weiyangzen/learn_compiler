# Research: sources/llvm-project/llvm/tools/llvm-libtool-darwin/llvm-libtool-darwin.cpp

Source group: `group-007205-f658d4158197`
Grouped report: `Docs/researches/groups/group-007205-f658d4158197_research.md`

## `sources/llvm-project/llvm/tools/llvm-libtool-darwin/llvm-libtool-darwin.cpp`
- Purpose: Darwin `libtool`-style archive builder for static libraries, including fat/universal outputs assembled from Mach-O objects, LLVM bitcode, archives, and universal binaries.
- Important symbols/config: global CLI state (`OutputFile`, `InputFiles`, `ArchType`, `LibraryOperation`, `DeterministicOption`, `WarningsAsErrors`), `Config` for determinism and selected CPU type/subtype, `MembersData`/`NewArchiveMemberList` for per-architecture member grouping, `MembersBuilder` for flattening and validating inputs.
- Dependencies: LLVM option-table generation via `Opts.inc`; `ArchiveWriter`, `IRObjectFile`, `MachOUniversal(Binary|Writer)`, `ObjectFile`, `LLVMContext`, and `DependencyInfo`.
- Integration role: parses Darwin-specific CLI, resolves `-l` inputs via search paths, expands `-filelist`, filters by `-arch_only`, warns/errors on no-symbol objects, writes either one Darwin archive or a universal binary of per-arch archives.
- Risks: heavy global mutable state; many early-exit error paths; ownership is subtle when flattening archives/universal binaries because member buffers outlive extracted members via `FileBuffers`; duplicate detection is warning-only unless `-warnings_as_errors`; architecture matching intentionally relaxes subtype rules for some CPUs.
- Study notes: `acceptFileArch` and `getCPUID` encode cctools compatibility quirks; `buildSlices` + `writeUniversalBinary` is the multi-arch output path; `processArchive` and `addUniversalMembers` are the flattening core.
