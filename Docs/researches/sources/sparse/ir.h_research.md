# Research: sources/sparse/ir.h

## Purpose
`ir.h` declares the IR validation entry point for sparse's linearized representation.

## Important APIs/Data Structures
- Includes `linearize.h` so callers can pass `struct entrypoint`.
- Declares `int ir_validate(struct entrypoint *ep)`.

## Control Flow
No runtime control flow exists in the header. Implementation is in `ir.c`.

## Dependencies
It depends on `linearize.h` and therefore on the IR structure definitions.

## Integration Points
Any pass that wants debug validation after linearization or optimization can include this header and call `ir_validate()`.

## Risks
Tight inclusion of `linearize.h` means changes in IR definitions can ripple through validator users. The validator can abort in debug mode, so callers should use it intentionally.

## Test/Build Signals
Compile signal is successful inclusion by pass code. Runtime signal is zero return for valid entrypoints and aborting diagnostics for invalid IR under debug settings.
