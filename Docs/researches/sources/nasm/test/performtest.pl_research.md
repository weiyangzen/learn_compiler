# Research: sources/nasm/test/performtest.pl

## Purpose
Runs NASM test cases declared in source comments, captures stdout/stderr/output files, and optionally compares against golden results.

## Important APIs/Data Structures
Important Perl elements include subroutines `perform`, arrays `failedfiles`, and modules `strict`, `warnings`, `Getopt::Long`, `Pod::Usage`, `File::Basename`, `File::Compare`, `File::Copy`, `File::Path`. The primary data is generated NASM source text or, for the harness, parsed `Testname` records and per-test output directories.

## Control Flow
`perform()` reads `Testname` metadata from each assembly file, invokes the selected NASM executable, moves declared output files into a result tree, and optionally compares them against golden files. The command-line parser selects clean, diff, golden, quiet, NASM path, and test file behavior before iterating test inputs.

## Dependencies
This file depends on Perl and the modules or built-ins visible in the source (`strict`, `warnings`, `Getopt::Long`, `Pod::Usage`, `File::Basename`, `File::Compare`, `File::Copy`, `File::Path`). Generated fixtures depend on NASM accepting the emitted syntax.

## Integration Points
This is the direct integration point between source-level `Testname` comments and stored NASM regression outputs.

## Risks
Key risks are shell command construction depends on trusted test metadata; stale output directories or missing declared files can create misleading diffs; byte-vs-text comparison must match the expected file type.

## Test/Build Signals
Signals include a zero process result for passing cases, populated `testresults` or `golden` subdirectories, and meaningful diffs only when generated stdout/stderr/output bytes change.
