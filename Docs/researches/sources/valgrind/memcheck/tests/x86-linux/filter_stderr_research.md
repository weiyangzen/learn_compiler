# Research: sources/valgrind/memcheck/tests/x86-linux/filter_stderr

## Purpose

`filter_stderr` delegates x86 Linux-specific tests to the parent Memcheck stderr filter through a local path.

## Important APIs/Data Structures

The script has a shell shebang and executes `../filter_stderr "$@"`. It defines no local data.

## Control Flow

All input and arguments are forwarded to the parent filter; output is whatever the parent script produces.

## Dependencies

It depends on `/bin/sh` and the parent `../filter_stderr` script.

## Integration Points

The local Makefile distributes this script for `.vgtest` files in `x86-linux` that expect an architecture-local filter name.

## Risks

The relative path must remain valid. Parent filter behavior changes directly affect all local tests using this wrapper.

## Test/Build Signals

Success is equivalent normalized stderr to invoking the parent filter directly. Executable permissions are required for harness use.
