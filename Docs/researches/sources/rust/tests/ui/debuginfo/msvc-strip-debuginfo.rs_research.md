# Research: sources/rust/tests/ui/debuginfo/msvc-strip-debuginfo.rs

## Purpose
This MSVC-only run-pass test checks that `-C strip=debuginfo` still leaves a related PDB file next to the executable. It captures platform-specific strip behavior.

## Important APIs/Data Structures
The helper `is_related_pdb<P: AsRef<Path>>(path, exe)` compares lowercase extension `pdb` and matching file stems. `main()` inspects the current executable directory.

## Control Flow
`main()` obtains `current_exe`, reads its parent directory, filters successful directory entries, and asserts that a matching PDB exists.

## Dependencies
It uses `std::env`, `std::fs::read_dir`, `std::path::Path`, and the MSVC linker/debug-info model.

## Integration Points
The test integrates rustc codegen option `strip=debuginfo`, Windows MSVC artifact layout, and runtime filesystem verification.

## Risks
It is intentionally `only-msvc`; running on other targets would not provide the same PDB semantics. Directory layout changes in the test harness could affect the assertion.

## Test/Build Signals
Expected signal is successful run on MSVC with a sibling PDB matching the executable stem.
