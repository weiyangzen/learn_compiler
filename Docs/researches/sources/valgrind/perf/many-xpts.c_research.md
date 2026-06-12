# Research: sources/valgrind/perf/many-xpts.c

## Purpose

`many-xpts.c` creates a large number of allocations with distinct execution contexts. It is designed to stress Valgrind's execution-point/XTree machinery by producing many unique stack traces, then repeatedly duplicating or reusing those context trees through additional allocations.

## Important APIs/Data Structures

- `nth_bit(x, n)`: extracts bit `n` from integer `x`.
- `Fn(N, Np1)`: macro generating functions `aN` that call the next function in the chain.
- `a999(int x)`: terminal function that allocates `100` bytes.
- Generated functions `a0` through `a17`: form a call chain that encodes bits of the input into the stack trace shape.
- `main(void)`: drives the initial context explosion and a second allocation/free churn loop.

## Control Flow

The first loop calls `a0(i)` for every `i` from `0` to `(1 << 18) - 1`. Each call descends through the generated `aN` functions and terminates in `malloc(100)`. The comments describe the intended stack trace as a representation of `i`, with each function corresponding to one bit.

The second loop runs `100000` iterations and repeatedly allocates and immediately frees blocks through `a1(234)` and `a2(111)`. This adds high-frequency reuse pressure after the large XTree has been created.

## Dependencies

The file includes `stdlib.h` and depends only on libc `malloc` and `free`.

## Integration Points

This is a standalone Valgrind performance fixture. It integrates through its allocation behavior rather than printed output; there is no stdout success marker. It should be useful with tools or modes that maintain execution-context trees for heap events.

## Risks

The generated `Fn` functions use identical conditional branches in the current source expression, so the semantic call target does not differ by bit even though each generated function adds a stack frame. The first loop leaks all `(1 << 18)` allocations by design, which is substantial heap pressure. Compiler optimization can also affect stack shape unless the benchmark build settings preserve the intended call frames.

## Test/Build Signals

The program exits `0` with no output after creating the allocations and completing the churn loop. Useful validation is tool-side: observing many allocation contexts and acceptable runtime/memory behavior under Valgrind.
