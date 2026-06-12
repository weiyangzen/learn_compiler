# Research: sources/sparse/ssa.h

## Purpose
`ssa.h` exposes the SSA conversion pass.

## Important APIs/Data Structures
It forward declares `struct entrypoint` and declares `void ssa_convert(struct entrypoint *ep)`.

## Control Flow
The header has no executable logic. Including code calls `ssa_convert()` on a linearized entrypoint when it wants local variable promotion and phi insertion.

## Dependencies
The header intentionally avoids including full linear IR definitions by using a forward declaration.

## Integration Points
Optimization or flow passes include this header before invoking the SSA converter implemented in `ssa.c`.

## Risks
The narrow declaration means callers must ensure the entrypoint has valid basic blocks, accesses, dominance information, and pseudo use lists before calling.

## Test/Build Signals
Build signals are signature agreement between this header and `ssa.c`. Runtime signals come from promotion tests in SSA users.
