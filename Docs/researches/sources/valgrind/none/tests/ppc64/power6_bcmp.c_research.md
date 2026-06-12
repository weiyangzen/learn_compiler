# Research: sources/valgrind/none/tests/ppc64/power6_bcmp.c

## Purpose

`power6_bcmp.c` exhaustively tests the Power6 `cmpb` instruction's byte-comparison mask behavior. It constructs 64-bit words where selected byte lanes match and all other lanes differ, runs `cmpb`, and verifies the result mask has `0xff` exactly in the matching lanes.

## Important APIs and Data Structures

- `CMPB(result, a, b)` wraps inline assembly for `cmpb %0, %1, %2`, writing the instruction result to a general-purpose register.
- `main()` performs the entire test using nested loops over byte-lane masks and byte values.
- `mask` is an unsigned long with one `0xff` byte per lane expected to compare equal.
- `a` is built from matching byte value `j` in masked lanes and differing byte value `k` in unmasked lanes.
- `b` is filled with byte value `j` in every lane.
- `result` is compared against `mask` after `cmpb`.

## Control Flow

The outer loop iterates over all nonzero 8-bit lane-selection masks from 1 to 255 and expands each selected bit into a corresponding `0xff` byte in `mask`. The inner loops iterate all byte values `j` and `k`; when `j != k`, they build `a` and `b`, execute `cmpb`, and check that the instruction result equals the expected lane mask. On the first mismatch the program prints `mask`, `a`, `b`, and `result`, then exits with status 1. If all combinations pass, it exits zero without output.

## Dependencies

The test depends on ppc inline assembly support for `cmpb`, 64-bit `unsigned long` behavior on the target, and standard C I/O/exit APIs. `Makefile.am` builds `power6_bcmp` as a check program under the shared ppc64 test flags.

## Integration Points

This is a focused standalone regression test in the ppc64 `none` test suite. It complements generated instruction sweeps by checking one instruction across a dense set of byte-lane/value combinations and by using exit status plus optional failure output as its signal.

## Risks

The loop space is large: 255 lane masks times 256 by 256 byte pairs minus equal pairs, so the test is computationally heavier than a sample-based check. It assumes `unsigned long` is wide enough for all eight byte lanes; that matches the ppc64 context but would not be portable to a 32-bit build. Constants such as `0xff00000000000000` must be represented correctly by the compiler as unsigned-long-width values.

## Test/Build Signals

Build success requires assembler and target support for `cmpb`. Runtime success is silent exit status 0. Any printed four-column line followed by exit status 1 identifies a specific mask/input/result mismatch in Valgrind's or the host's `cmpb` behavior.
