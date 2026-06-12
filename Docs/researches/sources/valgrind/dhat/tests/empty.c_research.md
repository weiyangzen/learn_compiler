# Research: sources/valgrind/dhat/tests/empty.c

## Purpose

`empty.c` is the minimal DHAT heap-mode regression for a program with no explicit allocations. It ensures the tool and viewer handle an empty `pps` array and zero totals correctly.

## Important APIs/data structures

The file defines only `main()` and uses no library allocation APIs or DHAT client requests.

## Control flow

`main()` immediately returns 0. Any DHAT output should therefore contain no program points from the client program, with only root/frame-table scaffolding and final instruction timing.

## Dependencies

The test depends on DHAT startup/finalization paths working when `ppinfo` remains empty. It also depends on the viewer synthesizing a root display node for empty data.

## Integration points

`empty` is built by `Makefile.am` and paired with `empty.vgtest` and `empty.stderr.exp`. `dh_test.js` includes an `empty` fixture to check exact viewer text for zero bytes, zero blocks, and root-only frame output.

## Risks

Runtime or libc startup allocations can vary, but DHAT's test environment and replacement behavior must keep the expected empty profile stable. The viewer must avoid divide-by-zero/NaN display issues when totals are zero.

## Test/build signals

Expected signals are a valid DHAT output file with `pps: []`, zero total/peak/end/read/write values, and successful viewer rendering of a single root PP with zero rates and percentages.
