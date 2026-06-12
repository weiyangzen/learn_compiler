# Research: sources/valgrind/none/tests/arm64/fmadd_sub.c

## Purpose
This ARM64 test exercises scalar fused floating-point multiply-add and multiply-subtract instructions in both single and double precision. It covers `FMADD`, `FNMADD`, `FMSUB`, and `FNMSUB`, printing both human-readable results and raw floating-point bit patterns for comparison.

## Important APIs/Data Structures
- `COUNT` fixes the number of test vector entries at five.
- `print_float(const char *ident, float x)` uses a union to print a `float` as a 32-bit hex payload and decimal value.
- `print_double(const char *ident, double x)` uses a union to print a `double` as a 64-bit hex payload and decimal value.
- `main(int argc, char **argv)` defines float and double arrays for `x`, `y`, and `z`, then drives each instruction variant through inline assembly.

## Control Flow
For each index from `0` to `COUNT - 1`, the program runs four 32-bit fused operations using `%s` vector-register operands and four 64-bit fused operations using `%d` operands. After each instruction it prints a label, an algebraic description using the input values, and the raw destination encoding.

## Dependencies
- Standard headers: `<math.h>`, `<stdint.h>`, `<stdio.h>`, and `<stdlib.h>`, though math and stdlib are not materially used in the visible body.
- AArch64 inline assembly support for scalar floating-point fused multiply-add/subtract instructions.
- IEEE-754-compatible `float` and `double` representations for the bit-printing unions.

## Integration Points
The file integrates with Valgrind's ARM64 floating-point instruction tests. Its output stream gives the test harness a detailed native-versus-Valgrind comparison for both numerical values and exact result bits after fused operations.

## Risks
- The printed algebra descriptions for negated forms are explanatory strings; the true authority is the executed opcode and raw destination bits.
- Exact fused results are sensitive to whether the instruction remains fused; compiler changes should not split the inline assembly but surrounding formatting and constants can still vary.
- `%016lx` assumes `uint64_t` is compatible with `unsigned long` on the target, which is true for typical AArch64 LP64 builds but not universally portable.

## Test/Build Signals
Build success requires AArch64 assembly acceptance for all four fused instruction forms. Runtime success is a deterministic output block for five vector entries, matching native hardware when executed under Valgrind.
