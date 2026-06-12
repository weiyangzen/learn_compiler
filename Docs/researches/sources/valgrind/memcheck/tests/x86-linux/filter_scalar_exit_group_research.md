# Research: sources/valgrind/memcheck/tests/x86-linux/filter_scalar_exit_group

## Purpose

`filter_scalar_exit_group` normalizes scalar syscall stderr while preserving `exit_group()` names that the shared filter would otherwise rewrite to `exit()`.

## Important APIs/Data Structures

The shell script uses two Perl one-liners around `../filter_stderr "$@"`. It temporarily rewrites `exit_group` to `EXIT_GROUP`, applies the parent filter, then restores the lowercase name.

## Control Flow

Stdin is transformed by the first Perl command, passed through the shared stderr filter, and transformed back by the second Perl command.

## Dependencies

It depends on `/bin/sh`, `perl`, and the parent `../filter_stderr` script.

## Integration Points

It supports the `scalar_exit_group` x86 Linux test, whose expected output intentionally distinguishes `exit_group()` from `exit()`.

## Risks

The temporary token must not collide with real output. If the parent filter changes its exit-group normalization strategy, this wrapper may need updates.

## Test/Build Signals

Success is filtered output where `exit_group` remains visible while all ordinary shared stderr normalization still occurs.
