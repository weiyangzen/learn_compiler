# Research: sources/yasm/modules/objfmts/bin/tests/multisect/vfollows-loop2-err.asm

## Purpose
Negative fixture for a direct self-cycle in `vfollows`.

## Important APIs/Data Structures
Uses `section sect vfollows=sect`, making the section's virtual placement depend on itself.

## Control Flow
The assembler parses the declaration and should reject it during layout validation.

## Dependencies
Depends on virtual-follow cycle checks distinct from physical-follow checks.

## Integration Points
Run by the multisect test harness as an expected-error case.

## Risks
If accepted, later virtual address calculation may recurse or produce undefined self-relative placement.

## Test/Build Signals
Passing requires nonzero exit status and matching `vfollows-loop2-err.errwarn`.
