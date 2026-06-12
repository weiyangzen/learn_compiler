# Research: sources/rust/tests/ui/debuginfo/msvc-strip-symbols.rs

## Purpose
This MSVC-only run-pass test checks that `-C strip=symbols` still emits a related PDB file. It complements the debuginfo-strip test with the stronger strip mode.

## Important APIs/Data Structures
`is_related_pdb<P: AsRef<Path>>` identifies a PDB by case-insensitive extension and matching stem. `main()` scans the current executable's directory.

## Control Flow
The binary locates itself, enumerates sibling files, ignores unreadable entries via `map_while`, and asserts that a related PDB exists.

## Dependencies
It depends on standard filesystem/path APIs and MSVC PDB behavior under `-C strip=symbols`.

## Integration Points
The file connects rustc stripping options, MSVC link outputs, and UI run-pass validation.

## Risks
The assertion is platform-artifact dependent and must remain MSVC-only. Changes to how PDBs are named or staged would require updating `is_related_pdb`.

## Test/Build Signals
Expected signal is successful run on MSVC with a PDB present despite symbol stripping.
