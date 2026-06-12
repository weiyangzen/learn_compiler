# Research: sources/nasm/test/absolute.asm

## Purpose
`absolute.asm` verifies NASM's `absolute` directive and symbol allocation relative to code labels, especially when combined with optional `org` handling.

## Important APIs/Data Structures
The fixture uses optional `%ifmacro org`, `org 7c00h`, labels `init_foo` and `init_bar`, data references `[b1]` and `[b2]`, `absolute init_bar+7`, and reserve directives `resb`/`resd`.

## Control Flow
Executable code jumps from `init_foo` to `init_bar`, stores `dl` and `edx` through absolute symbols, runs padding NOPs, and returns. The `absolute` block then defines symbols whose offsets are assembled as absolute/reserved locations rather than emitted data.

## Dependencies
It depends on NASM `absolute`, `org`, reserve directives, flat binary address calculations, and symbol resolution.

## Integration Points
The harness assembles to `absolute.bin` and compares binary plus diagnostics.

## Risks
Symbol address expectations are sensitive to instruction length, `org` macro availability, and how reserved storage in an absolute section affects output versus symbol values.

## Test/Build Signals
Passing signals include stable absolute references in the generated binary and no unexpected warnings/errors.
