# Research: sources/nasm/travis/test/_file_.asm

## Purpose
Fixture for __FILE__ and __LINE__ preprocessor directive expansion in flat binary output.

## Important APIs/Data Structures
Uses DB __FILE__ with CRLF string literals and DW __LINE__ twice.

## Control Flow
Assembly proceeds top to bottom through directives and macro expansion, then NASM emits bytes or diagnostics according to the command-line format used by the surrounding test harness.

## Dependencies
Depends on NASM built-in parser, preprocessor, instruction tables, and output backends named by test metadata; no runtime library dependency is present.

## Integration Points
Integrated by its paired JSON descriptor under sources/nasm/travis/test, which selects format/options and expected output files.

## Risks
Small syntax changes can alter exact bytes or diagnostic ordering. Tests that intentionally fail must keep expected-error semantics aligned with the harness.

## Test/Build Signals
Build signal is determined by the paired JSON descriptor and nasm-t.py comparison.
