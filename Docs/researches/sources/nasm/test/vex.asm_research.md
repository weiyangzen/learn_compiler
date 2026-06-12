# Research: sources/nasm/test/vex.asm

## Purpose
Prefix-selection regression for explicit {rex}, {vex}, {vex2}, {vex3}, and {evex} decorators and their error cases.

## Important APIs/Data Structures
Uses decorated ADD/COMISD/VCOMISD forms, high-byte registers, r8/r31 memory addressing, BITS changes under ERROR, and conditional ERROR blocks.

## Control Flow
Normal flow assembles valid decorated instructions; ERROR blocks gate invalid prefix/register combinations in tiers.

## Dependencies
Depends on NASM built-in parser, preprocessor, instruction tables, and output backends named by test metadata; no runtime library dependency is present.

## Integration Points
Integrated through NASM test metadata comments or paired Travis JSON descriptors that invoke nasm and compare stdout, stderr, or produced binary/object files.

## Risks
Diagnostics can be shadowed by different passes, as noted in comments. Prefix forcing rules are especially sensitive to instruction-table changes.

## Test/Build Signals
Normal assembly should succeed; ERROR-defined variants should fail with stable diagnostics.
