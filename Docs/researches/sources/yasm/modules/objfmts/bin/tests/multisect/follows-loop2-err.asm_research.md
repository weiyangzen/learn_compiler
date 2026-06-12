# Research: sources/yasm/modules/objfmts/bin/tests/multisect/follows-loop2-err.asm

## Purpose
Negative fixture for detecting a direct self-cycle in a raw-binary `follows` section attribute.

## Important APIs/Data Structures
Uses `section sect follows=sect`, making the section depend on itself for file placement.

## Control Flow
The assembler parses one section declaration and should fail during section layout validation.

## Dependencies
Depends on the same `follows=` resolver used by successful multisect layout tests.

## Integration Points
Executed by `bin_multi_test.sh` as an expected-error fixture based on its name.

## Risks
Self-cycles are a common edge case separate from multi-section cycles; accepting this would make layout semantics undefined.

## Test/Build Signals
Expected signal is a nonzero Yasm exit and a stderr diff matching `follows-loop2-err.errwarn`.
