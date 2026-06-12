# Research: sources/valgrind/none/tests/amd64/fb_test_amd64_muldiv.h

## Purpose

This header is a macro template for multiply and divide instruction tests in the `fb_test_amd64` harness. It generates width-specific helpers for one-operand `mul`, `imul`, `div`, and `idiv` forms that use implicit accumulator registers.

## Important APIs/Data Structures

- Generated functions: `test_<OP>b`, `test_<OP>w`, `test_<OP>l`, and `test_<OP>q`.
- Each helper accepts high accumulator input, low accumulator input, and divisor/multiplier input as `int64` values.
- The inline assembly binds results through `%rax` and `%rdx` using `"=a"` and `"=d"` constraints.
- Uses `OP`, `stringify`, `glue`, `xxprintf`, and `CC_MASK` supplied by the including file.

## Control Flow

For each operand width, the generated helper initializes `%rax` and, where needed, `%rdx` from C variables, clears incoming flags to zero through `pushq`/`popfq`, executes the configured instruction, reads flags back, and hashes a formatted record through `xxprintf`. Byte, word, long, and quadword helpers differ mainly in instruction suffix, operand constraint, and printed accumulator widths.

## Dependencies

- Not standalone; it depends on `fb_test_amd64.c` for types, macros, and output.
- Requires amd64 GNU inline assembly and implicit accumulator instruction semantics.
- Depends on `CC_MASK` being set appropriately by the including file before inclusion.

## Integration Points

- Included by `fb_test_amd64.c` under `OP mul`, `OP imul`, `OP div`, and `OP idiv`.
- Generated helpers are called from `test_mul()` alongside explicit two-operand and immediate `imul` tests in the parent file.
- Output contributes to the parent MD5 digest rather than direct stdout lines.

## Risks

- Divide instructions can trap on divide-by-zero or quotient overflow, so caller-selected operands must remain valid.
- Incorrect `%rax`/`%rdx` constraints would invalidate the implicit-operand semantics being tested.
- Signed and unsigned operations share the same template shape, so the selected `OP` must match the operand cases in the caller.
- The header undefines `OP` at the end, so including code must define it again for each instantiation.

## Test/Build Signals

- Build signal: success appears through `fb_test_amd64.c` compiling after template expansion.
- Runtime signal: generated multiply/divide records are hashed by `xxprintf` during `test_mul()`.
- Failure signal: traps in divide cases, invalid assembly constraints, or changed final MD5 in the parent harness indicate issues in this template's generated tests.
