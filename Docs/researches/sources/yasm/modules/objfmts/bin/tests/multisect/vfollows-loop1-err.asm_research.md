# Research: sources/yasm/modules/objfmts/bin/tests/multisect/vfollows-loop1-err.asm

## Purpose
Negative fixture for detecting an indirect cycle in virtual section ordering.

## Important APIs/Data Structures
Uses two section declarations with `vfollows=` attributes forming a two-node cycle.

## Control Flow
No bytes are emitted. Assembly should fail when the virtual dependency graph is resolved.

## Dependencies
Depends on the bin object format's virtual layout resolver and diagnostics.

## Integration Points
Handled as an expected-error fixture by `bin_multi_test.sh`.

## Risks
Virtual dependency cycles can be missed if only physical `follows` edges are validated.

## Test/Build Signals
Passing means a nonzero assembler exit and stderr matching `vfollows-loop1-err.errwarn`.
