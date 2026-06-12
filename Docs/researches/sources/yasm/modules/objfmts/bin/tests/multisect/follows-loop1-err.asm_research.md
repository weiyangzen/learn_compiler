# Research: sources/yasm/modules/objfmts/bin/tests/multisect/follows-loop1-err.asm

## Purpose
Negative fixture for detecting an indirect cycle in raw-binary section file-order dependencies.

## Important APIs/Data Structures
Uses two `section` declarations with `follows=` attributes: `sect1 follows=sect2` and `sect2 follows=sect1`.

## Control Flow
No code is emitted. Assembly attempts to build the section dependency graph and should reject the two-node cycle.

## Dependencies
Depends on the bin object format's section ordering resolver and diagnostic reporting.

## Integration Points
`bin_multi_test.sh` recognizes the `err` filename and expects a nonzero assembler exit plus matching `.errwarn`.

## Risks
Cycle detection must catch dependencies even when sections are otherwise empty. A missed cycle could lead to unstable ordering or infinite layout processing.

## Test/Build Signals
Passing means Yasm returns an error and stderr matches `follows-loop1-err.errwarn`.
