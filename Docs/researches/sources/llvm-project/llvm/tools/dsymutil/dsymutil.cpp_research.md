# Research: sources/llvm-project/llvm/tools/dsymutil/dsymutil.cpp

Source group: `group-007196-360d3529e5fc`
Grouped report: `Docs/researches/groups/group-007196-360d3529e5fc_research.md`

## `sources/llvm-project/llvm/tools/dsymutil/dsymutil.cpp`
- Purpose: dsymutil CLI entry point, option parsing, validation, bundle/output creation, multi-arch orchestration, verification, and optional codesigning.
- Important symbols: `DsymutilOptions`, `getOptions`, `verifyOptions`, `getAccelTableKind`, `getDWARFLinkerType`, `getReproducerMode`, `getVerifyKind`, `getOutputFileName`, `verifyOutput`, `codesignBundle`, `dsymutil_main`.
- Dependencies: generated `Options.inc`, `BinaryHolder`, debug-map parsing, `DwarfLinkerForBinary`, `MachOUtils`, `Reproducer`, DWARF verifier, thread pool, filesystem/process helpers.
- Integration role: top-level coordinator that turns command-line intent into per-architecture `DebugMap` links and final universal/bundle outputs.
- Risks: many behaviors are platform/tool dependent (`lipo`, `codesign`, bundle layout); output verification is skipped in several cases; threading strategy is adjusted dynamically and crashes trigger reproducer generation via `CrashRecoveryContext`.
- Study notes: the runtime pipeline is `parse args -> create repro VFS -> parse allow/disallow YAML -> parse debug maps -> compute output location -> schedule per-arch link jobs -> optionally merge temp slices -> optionally codesign`. `LinkOptions` is filled here almost entirely.
