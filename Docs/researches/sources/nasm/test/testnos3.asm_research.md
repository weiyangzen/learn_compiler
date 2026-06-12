# Research: sources/nasm/test/testnos3.asm

## Purpose
Large double-precision floating literal conversion corpus derived from arithmetic test data. Each decimal literal is paired with the expected 64-bit IEEE encoding.

## Important APIs/Data Structures
Uses BITS 64 and repeated DQ decimal-float literal / hexadecimal expected-value pairs.

## Control Flow
NASM parses each decimal floating literal into a qword, then emits the explicit hex qword for adjacent comparison in output.

## Dependencies
Depends on NASM numeric lexer and floating conversion path.

## Integration Points
Integrated through NASM test metadata comments or paired Travis JSON descriptors that invoke nasm and compare stdout, stderr, or produced binary/object files.

## Risks
Decimal-to-binary rounding, exponent extremes, and no-SSE/floating-library build variants are the primary risk surface.

## Test/Build Signals
Flat binary comparison should show each generated literal matching the expected qword partner.
