# Research: sources/nasm/test/perf/macro.pl

## Purpose
Generates a large macro-definition/use workload for preprocessor macro lookup performance testing.

## Important APIs/Data Structures
Important Perl elements include subroutines none visible, arrays none visible, and modules none visible. The primary data is generated NASM source text or, for the harness, parsed `Testname` records and per-test output directories.

## Control Flow
The script accepts an optional length argument, falls back to a large default workload, prints initial NASM mode/section setup where needed, then loops to emit labels, macro definitions, or random instruction tokens. `token.pl` seeds the random generator for deterministic output.

## Dependencies
This file depends on Perl and the modules or built-ins visible in the source (`rand`, loops, and standard output). Generated fixtures depend on NASM accepting the emitted syntax.

## Integration Points
The generated assembly is piped or redirected into NASM performance runs to measure lookup/tokenization behavior without storing enormous static fixtures.

## Risks
Key risks are large defaults can be expensive; generated output is intentionally huge; changes to random reference selection alter performance coverage.

## Test/Build Signals
A useful signal is that a small length argument produces syntactically valid assembly quickly, while the default length stresses runtime and memory without assembler crashes.
