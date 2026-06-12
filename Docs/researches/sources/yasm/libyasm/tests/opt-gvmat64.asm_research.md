# Research: sources/yasm/libyasm/tests/opt-gvmat64.asm

## Purpose
Regression input for NASM/Yasm parsing and optimization of a large 64-bit zlib longest_match assembly routine. It stresses `%define`, `%ifdef`, section switching, 64-bit registers, memory operands, local stack-frame aliases, conditional moves, prefetch, string data emission, and MASM-like comments/labels in one realistic file.

## Important APIs/Data Structures
Defines `longest_match` and `match_init` labels, many `%define` constants for stack slots and zlib structure offsets, conditional `INFOZIP` extern declarations, and raw `db` trailer data. Data structures are represented as fixed offsets from `rcx` or extern globals rather than C structs.

## Control Flow
Assembly starts with macro constants, optionally declares data externs, saves callee-saved registers, initializes zlib match state, enters unrolled lookup loops, performs 8-byte compare chunks, updates `match_start`/best length, restores registers, and returns. Conditional assembly changes argument handling and `nice_match` sourcing.

## Dependencies
Depends on the NASM parser, x86-64 architecture backend, expression evaluator for `%define` arithmetic, object-format handling of `extern`, and optimizer passes that size/resolve branches and immediates.

## Integration Points
Integrates as a high-coverage libyasm test fixture for real-world x86-64 syntax. It links expression handling, symbol resolution, conditional preprocessing, instruction encoding, and section/data emission paths.

## Risks
Risks include subtle regressions in 64-bit addressing, macro arithmetic, conditional branches, callee-save memory operands, or parser compatibility with code originally written for Microsoft ml64/NASM-like syntax. Fixed zlib offsets are intentionally brittle and useful for parser stress, not semantic validation of modern zlib layouts.

## Test/Build Signals
Build signal is successful assembly without parse/encoding errors. Because the file is a fixture, failures usually indicate backend or parser regression rather than a runtime longest_match test failure.
