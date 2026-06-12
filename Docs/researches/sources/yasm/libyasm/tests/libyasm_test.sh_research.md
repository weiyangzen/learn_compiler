# Research: sources/yasm/libyasm/tests/libyasm_test.sh

## Purpose

`libyasm_test.sh` is the shell harness entry for libyasm assembly fixture comparisons.

## Important APIs/Data Structures

The script delegates to `${srcdir}/out_test.sh` with suite name `libyasm_test`, fixture directory `libyasm/tests`, label `libyasm`, assembler flags `-f bin`, and an empty final argument.

## Control Flow

The script invokes the shared output-test runner and exits with the runner's status.

## Dependencies

It depends on `srcdir` being set by the build/test environment, `out_test.sh`, fixture files, expected `.hex` outputs, expected `.errwarn` files, and an assembler executable configured by the broader harness.

## Integration Points

This connects the assembly fixtures in `Makefile.inc` to `make check`.

## Risks

If `srcdir` or `out_test.sh` is unavailable, all assembly fixtures fail independently of libyasm behavior. The fixed `-f bin` flag means these fixtures specifically test raw binary output semantics.

## Test and Build Signals

The script should return zero when every fixture output and diagnostic file matches expectations.
