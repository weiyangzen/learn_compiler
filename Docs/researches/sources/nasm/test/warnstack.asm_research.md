# Research: sources/nasm/test/warnstack.asm

## Purpose
Warning stack regression for [warning push], [warning pop], and selective disabling of user warnings.

## Important APIs/Data Structures
%warning, [warning push], [warning pop], and [warning -user].

## Control Flow
Emits good warnings, suppresses bad warnings under pushed state, pops state, disables warnings again, then pops beyond explicit state to test reset behavior.

## Dependencies
Depends on NASM warning-state stack and user warning category.

## Integration Points
Integrated through NASM test metadata comments or paired Travis JSON descriptors that invoke nasm and compare stdout, stderr, or produced binary/object files.

## Risks
Warning stack underflow/reset semantics can silently change visible diagnostics.

## Test/Build Signals
Expected signal is the precise warning set: only intended Good warnings plus the reset behavior comment.
