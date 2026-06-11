# Research: sources/llvm-project/llvm/tools/llvm-gsymutil/llvm-gsymutil.cpp

Source group: `group-007203-28c94fbe98dd`
Grouped report: `Docs/researches/groups/group-007203-28c94fbe98dd_research.md`

## `sources/llvm-project/llvm/tools/llvm-gsymutil/llvm-gsymutil.cpp`
- Purpose: implements GSYM file dumping, address lookup, DWARF/object-to-GSYM conversion, verification, merged-function handling, and lookup benchmarking.
- Important symbols: custom `GSYMUtilOptTable`, many global option state variables, `parseArgs()`, object/image-base helpers, `resolveSymtabObject()`, `handleObjectFile()`, `handleBuffer()`, `convertFileToGSYM()`, `doLookup()`, `benchmarkReader()`, and `llvm_gsymutil_main()`.
- Dependencies: LLVM object/DWARF/GSYM libraries, JSON, regex, driver support, and Mach-O universal-binary helpers.
- Integration role: end-user frontend for generating and querying GSYM symbolication databases across ELF and Mach-O inputs.
- Risks: global mutable option state makes reuse awkward; some error paths call helper `error()` that exits immediately, mixing `Expected`-style propagation with process termination; architecture matching logic for symtab sidecars is strict and easy to trip.
- Study notes: conversion path builds a `GsymCreatorV1` or `V2` based on `--output-version`, optionally merges identical-address functions before symbol-table import, and can emit categorized JSON error summaries from `OutputAggregator`.
